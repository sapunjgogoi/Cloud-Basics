📌 1. How Computers Actually Work

--Cloud is nothing but renting powerful computers over the internet--

A computer mainly consists of:

1. CPU
2. RAM
3. Storage
4. Network Interface Card (NIC)

---

## 🧠 1. CPU (Central Processing Unit)

### What it does:
- Executes instructions
- Performs calculations
- Controls system operations
- CPU performance is measured in GHz (clock speed)

### Important Terms:

### 🔹 Core
- A CPU can have multiple cores.
- Each core can run a separate task.
- Example: 4 cores = 4 tasks at the same time.

### 🔹 Thread
- A core can handle multiple threads using hyper-threading.
- Improves multitasking.

### 🔥 Cloud Connection:
When AWS says:
> t2.micro has 1 vCPU

That means you are getting virtual CPU power from a physical server in a data center.

---

## 🧠 2. RAM (Random Access Memory)

### What it does:
- Temporary memory
- Stores running applications
- Very fast
- RAM is volatile memory (data is lost when power is off).

If RAM is full:
- System slows down
- Applications may crash

### 🔥 Cloud Connection:
When a cloud instance says:
> 8GB RAM

It means your virtual machine can use 8GB temporary memory.

---

## 🧠 3. Storage
- Storage is non-volatile memory (data persists after shutdown).

### 🔹 HDD (Hard Disk Drive)
- Mechanical
- Slower
- Cheaper

### 🔹 SSD (Solid State Drive)
- No moving parts
- Faster
- More expensive

### 🔥 Cloud Connection:
In cloud:
- Block Storage (e.g., AWS EBS) behaves like a virtual hard disk.
- Object Storage (e.g., AWS S3) stores files as objects accessed over the internet.

---

## 🧠 4. Network Interface Card (NIC)

### What it does:
- Connects computer to network
- Sends & receives data

Without NIC:
- No internet
- No cloud
- No communication

## 🧠 5. Motherboard Basics

The motherboard is the primary circuit board that connects all hardware components of a computer.

### Key Components:
- CPU Socket
- RAM Slots
- Chipset
- Storage Connectors (SATA, NVMe)
- PCIe Slots
- Power Connectors
- Network Interface

The motherboard enables communication between CPU, memory, storage, and network components. Cloud infrastructure ultimately runs on physical servers built around high-performance motherboards.

------------------------------------------------END-------------------------------------------------