
# Raft Simulator - Developer and Architecture Guide

**Spesifikasi Teknis, Struktur Data, dan Implementasi Logika Konsensus**

Dokumen ini ditujukan sebagai panduan teknis bagi asisten praktikum atau mahasiswa yang ingin mengeksplorasi, memodifikasi, atau merampungkan modul laboratorium yang berada dalam status under development.

---

## Deep Dive: Struktur Data Inti Backend

Sistem ini dibangun di atas Flask tanpa menggunakan database eksternal untuk menjaga sifat in-memory dan volatile yang cocok untuk simulasi cepat.

### 1. Representasi State Node Raft (raft/node.py)

Setiap objek RaftNode melacak status internalnya menggunakan tipe data primitif Python dan dictionary:

```python
class RaftNode:
    def __init__(self, node_id: int):
        self.node_id = node_id
        
        # --- PERSISTENT STATE ---
        self.current_term = 0
        self.voted_for = None
        self.log = []  # List of dicts: [{"term": int, "command": str}]
        
        # --- VOLATILE STATE (ALL SERVERS) ---
        self.commit_index = 0
        self.last_applied = 0
        self.state = "FOLLOWER"  # FOLLOWER, CANDIDATE, LEADER
        
        # --- VOLATILE STATE (LEADERS ONLY) ---
        self.next_index = {}   # {node_id: index}
        self.match_index = {}  # {node_id: index}
        self.is_alive = True

```

---

## Implementasi Algoritma dan Teori

### Alur RPC AppendEntries (Sederhana)

Saat Leader mengirimkan entri log baru atau detak jantung (heartbeat), objek RaftCluster memanggil fungsi internal pada setiap objek Follower:

```python
def handle_append_entries(self, leader_term: int, leader_id: int, entries: list, leader_commit: int):
    # Aturan Safety 1: Tolak jika term dari leader lebih kecil dari term saat ini
    if leader_term < self.current_term:
        return {"success": False, "term": self.current_term}
        
    # Update term jika menemukan term yang lebih tinggi
    if leader_term > self.current_term:
        self.current_term = leader_term
        self.state = "FOLLOWER"
        self.voted_for = None
        
    # Replikasi entri ke log lokal
    if entries:
        self.log.extend(entries)
        
    # Update commit index berdasarkan instruksi leader
    if leader_commit > self.commit_index:
        self.commit_index = min(leader_commit, len(self.log))
        
    return {"success": True, "term": self.current_term}

```

---

## Ruang Pengembangan: Boilerplate Lab Baru

Untuk melanjutkan pengembangan Lab 2 (CRDT) dan Lab 3 (Distributed Transactions), Anda dapat menggunakan basis kode (boilerplate) di bawah ini.

### Lab 2: State-based G-Counter (crdt/g_counter.py)

Properti utama G-Counter adalah Grow-Only (hanya bisa bertambah) dengan fungsi penggabungan (merge) yang bersifat Idempotent, Commutative, dan Associative:

```python
class GCounter:
    def __init__(self, node_id: str, cluster_size: int):
        self.node_id = node_id
        # State: Dictionary yang mencatat nilai counter dari setiap node
        self.state = {str(i): 0 for i in range(cluster_size)}
        
    def increment(self, value: int = 1):
        """Hanya memperbarui index milik node itu sendiri"""
        if value < 0:
            raise ValueError("G-Counter cannot be decremented")
        self.state[self.node_id] += value
        
    def merge(self, remote_state: dict):
        """Menggabungkan state lokal dengan state remote menggunakan nilai maksimum"""
        for node_id, value in remote_state.items():
            self.state[node_id] = max(self.state.get(node_id, 0), value)
            
    def value(self) -> int:
        """Mengembalikan total akumulasi dari seluruh node"""
        return sum(self.state.values())

```

### Lab 3: State Machine Two-Phase Commit (transactions/two_phase_commit.py)

Implementasi sederhana untuk mensimulasikan blocking protocol pada transaksi terdistribusi:

```python
class TPCCoordinator:
    def __init__(self, participants: list):
        self.participants = participants # List of node_ids
        self.tx_state = "INIT"           # INIT, PREPARING, COMMITTED, ABORTED
        
    def execute_transaction(self, command: str) -> bool:
        # Phase 1: Prepare Phase
        self.tx_state = "PREPARING"
        votes = []
        
        for p in self.participants:
            # Mengirimkan request prepare ke partisipan (simulasi)
            vote = p.prepare(command) 
            votes.append(vote)
            
        # Jika ada satu saja node yang memilih 'VOTE_ABORT' atau mati, gagalkan transaksi
        if not all(votes):
            self.tx_state = "ABORTED"
            for p in self.participants:
                p.abort()
            return False
            
        # Phase 2: Commit Phase
        self.tx_state = "COMMITTED"
        for p in self.participants:
            p.commit()
        return True


---

