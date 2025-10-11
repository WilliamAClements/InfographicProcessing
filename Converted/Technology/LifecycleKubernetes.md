
# ⚙️ The Lifecycle of a Kubernetes Pod  
*By ByteByteGo*

---

## 🧾 1. Pod Manifest Creation  
A developer or user creates a **Pod Manifest** (YAML file) that defines:  
- Containers to run  
- Images to use  
- Resource requirements  
- Networking and storage configuration  

The manifest is submitted to the **API Server**.

---

## 🧠 2. API Server  
The **API Server**:  
- Validates the Pod manifest  
- Stores Pod details in **etcd** (Kubernetes’ key-value database)  
- Notifies the **Scheduler** that a new Pod needs placement  

🗃️ **Stored in:** etcd  
🔄 **Sends Pod details to:** Scheduler  

---

## 🗓️ 3. Scheduler  
The **Scheduler** decides *which Node* the Pod will run on based on:  
- Resource availability  
- Node affinity / anti-affinity rules  
- Taints and tolerations  
- Workload balance  

📤 **Select Node → Send to Kubelet**

---

## 🧩 4. Kubelet: Pod Sandbox Creation  
The **Kubelet** on the selected node:  
1. Creates a **Pod Sandbox**.  
2. Pulls required **container images** from the **Image Registry**.  
3. Prepares storage volumes.  
4. Sets up the **Network Namespace** and assigns an **IP address**.

🧱 **Pod Sandbox Includes:**  
- 🐳 Container Runtime  
- 💾 Prepare Volumes  
- 🌐 Network Namespace  
- 📍 IP Address Allocation  

---

## 🚀 5. Pod Stages  
Once initialized, the Pod transitions through several possible stages:

| Stage | Description |
|--------|--------------|
| 🕓 **Pending** | Pod accepted but containers not yet created |
| 🟢 **Running** | Pod successfully running containers |
| ✅ **Succeeded** | Containers completed successfully |
| ❌ **Failed** | Containers terminated with errors |
| ❓ **Unknown** | Pod state can’t be determined (e.g., node unreachable) |

---

## 🧱 6. Pod Containers  
Within the Pod Sandbox, **Containers** are started by the **Container Runtime**.  
They run until the Pod is either completed or deleted.

---

## ⏹️ 7. Termination Phase  
When a Pod is deleted:  
- Kubernetes sends a **SIGTERM** signal to each container.  
- Containers shut down gracefully (within a termination grace period).  

If not terminated in time → Kubernetes issues a **SIGKILL**.

---

## 🧹 8. Clean Up Resources  
After termination:  
- 🗑️ **Remove Containers**  
- 💾 **Release Volumes**  
- 🌐 **Clean Up Network Interfaces**

This ensures no leftover resources are consuming cluster capacity.

---

## 🔁 Summary Flow  

1️⃣ **Pod Manifest** → Submitted to API Server  
2️⃣ **API Server** → Validates, stores in etcd  
3️⃣ **Scheduler** → Selects Node  
4️⃣ **Kubelet** → Creates Pod Sandbox  
5️⃣ **Containers** → Pulled, started, and managed  
6️⃣ **Pod Stages** → Pending → Running → Succeeded / Failed  
7️⃣ **Termination** → SIGTERM → SIGKILL  
8️⃣ **Cleanup** → Remove Containers, Volumes, Networks  

---

🧭 **In Short:**  
A **Kubernetes Pod** lifecycle moves from **creation → scheduling → execution → termination → cleanup**, ensuring resource efficiency and cluster stability.

---
