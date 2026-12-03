## Hi, I'm Achintha 👋

Electronic & Telecommunication Engineering undergraduate at the **University of Moratuwa** (2023–2027) and Infrastructure Engineering intern at **MillenniumIT ESP**.

I work where **computer vision meets real deployment**: training deep-learning models, then making them small and fast enough to run on edge hardware, and building the infrastructure they run on.

- 🔬 **Final-year research:** distilling a 29M-parameter transformer for all-in-one image restoration into a CNN that runs on mobile NPUs
- 🛠️ **At work:** Linux, VMware vSphere and Kubernetes platforms
- 📫 **Reach me:** [LinkedIn](https://www.linkedin.com/in/achintha-rukshan-583671344/) · achinthar456@gmail.com

---

### Featured work

**[fyp-adair-distill](https://github.com/achintha-hathurusingha/fyp-adair-distill)**: Edge-deployable all-in-one image restoration (denoise, derain, dehaze)<br>
Cross-architecture knowledge distillation from [AdaIR](https://github.com/c-yn/AdaIR) (ICLR 2025) into NAFNet, targeting INT8 deployment on Qualcomm QNN, TFLite and Jetson TensorRT. Config-driven, seeded and test-gated experiment pipeline, with an NPU operator sweep confirming zero CPU fallback.<br>
`PyTorch` `Knowledge Distillation` `ONNX / QNN` `Computer Vision`

**[AgroAi](https://github.com/achintha-hathurusingha/AgroAi)**: Can retrieval-augmented generation make vision-language models better at diagnosing crop disease?<br>
Built a multimodal RAG pipeline over a 17.5k-fact agricultural corpus, then traced its failures with oracle retrieval and an error taxonomy. Switching to cross-modal (SigLIP) visual retrieval gave a large, statistically significant improvement over VLM-only diagnosis.<br>
`Qwen3-VL` `SigLIP` `RAG` `Evaluation design`

**[Mudalali](https://github.com/achintha-hathurusingha/Mudalali)**: An AI shopkeeper for WhatsApp<br>
Reads Singlish, drafts replies and captures orders for Sri Lankan shops that sell over WhatsApp, and never sends without the owner's approval. It's an order pipeline with the LLM as one replaceable layer, backed by Postgres and a multi-turn conversation test suite that compares Gemini and Claude.<br>
`TypeScript` `LLMs` `PostgreSQL` `WhatsApp`

**[vmware-azure-hybrid-idp](https://github.com/achintha-hathurusingha/vmware-azure-hybrid-idp)**: Internal developer platform on self-managed VMware<br>
RKE2 Kubernetes on vSphere with Harbor and Trivy, Longhorn, MetalLB, Gitea Actions CI, Argo CD GitOps, and Crossplane with Azure providers.<br>
`Kubernetes` `GitOps` `VMware` `Crossplane`

**[mcp-vcenter-agent](https://github.com/achintha-hathurusingha/mcp-vcenter-agent)**: *(in progress)* Natural-language vCenter operations agent<br>
LangGraph agent over a 36-tool vCenter registry (pyVmomi), with a safety layer that blocks destructive actions. FastAPI and Next.js, shipped to RKE2 with GitHub Actions and Argo CD.<br>
`LangGraph` `MCP` `FastAPI` `Next.js`

---

### Toolbox

**ML / CV:** Python · PyTorch · OpenCV · LangChain / LangGraph<br>
**Backend:** FastAPI · TypeScript / Node.js · PostgreSQL<br>
**Infrastructure:** Linux (RHEL) · Docker · Kubernetes (RKE2) · Argo CD · VMware vSphere · AWS (EC2)<br>
**Embedded:** C++ · Arduino
