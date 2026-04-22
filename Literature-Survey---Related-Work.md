# 📚 Literature Survey & Related Work

This page explores the current landscape of deepfake and AI-generated content detection, summarizing key research papers and comparing the **Pinnacle Suite** with existing industry tools.

---

## 🔬 Research Paper Summaries

### 1. "Detecting Deep-Fake Videos from Phoneme-Viseme Mismatches" (Agarwal et al., 2020)
*   **Focus**: Audiovisual consistency.
*   **Key Insight**: This research identifies that many deepfake generators fail to perfectly synchronize specific mouth shapes (visemes) with the corresponding speech sounds (phonemes). It highlights the importance of "cross-modal" forensics.
*   **Relevance to Pinnacle**: Our project adapts this multimodal thinking by checking both audio biometrics (Wav2Vec2) and visual structures concurrently.

### 2. "DetectGPT: Zero-Shot Machine-Generated Text Detection" (Mitchell et al., 2023)
*   **Focus**: Large Language Model (LLM) detection.
*   **Key Insight**: The authors discovered that machine-generated text tends to occupy "negative curvature" regions of a model's log probability. This allows for detection without needing a specific labeled dataset of "human vs. AI" text.
*   **Relevance to Pinnacle**: Informed our Text Pipeline's approach to semantic analysis and probability-based scoring for ChatGPT and Gemini outputs.

### 3. "DeepFakesON-Phys: Facial-Physics-based Deepfake Detection" (Hernandez-Ortega et al., 2021)
*   **Focus**: Biometric and physiological signals.
*   **Key Insight**: This paper proposes using Remote Photoplethysmography (rPPG) to detect heart rate and blood flow markers that are often absent or inconsistent in deepfakes.
*   **Relevance to Pinnacle**: Our Thermal Pipeline utilizes similar physiological marker analysis to detect inconsistencies in infrared/thermal synthetic faces.

### 4. "Deepfake Detection using Vision Transformers" (Mitrovic et al., 2021)
*   **Focus**: High-frequency visual artifacts.
*   **Key Insight**: Demonstrates that Vision Transformers (ViT) out-perform standard CNNs in identifying subtle global perturbations and GAN-generated texture fingerprints.
*   **Relevance to Pinnacle**: Guided our choice of SigLIP2 and other transformer-based vision backends for the image forensic core.

---

## 🛠️ Existing Tools & Technologies
The current market for forensic detection is divided into specialized tools:

*   **Sensity AI**: An enterprise platform focused on detecting image/video deepfakes with a heavy emphasis on identity verification and KYC.
*   **Reality Defender**: A robust multi-modal detector used by large-scale institutions to protect against audio and video manipulation.
*   **Deepware Scanner**: A popular open-source utility that provides simple web-based deepfake scanning but lacks advanced text and document forensics.
*   **Sentinel**: Focuses on countering "Info-Ops" and disinformation by verifying media authenticity for journalists and governments.

---

## 📊 Technical Comparison Table

| Feature | **Pinnacle Finals Suite** | Sensity / Sentinel | Reality Defender | Deepware (Open) |
| :--- | :---: | :---: | :---: | :---: |
| **Modality Support** | **Full (6+ Channels)** | Image/Video | Audio/Image/Video | Image/Video Only |
| **Text/PDF Forensics** | ✅ Yes | ❌ No | ❌ No | ❌ No |
| **3D Immersive UI** | ✅ Yes (Premium) | ❌ Standard | ❌ Dashboard | ❌ Basic |
| **Phishing Heuristics**| ✅ Yes | ❌ No | ❌ No | ❌ No |
| **Real-time Feedback** | ✅ Yes | 🟡 Delayed | ✅ Yes | 🟡 Delayed |
| **Architecture** | FastAPI / Modular | Proprietary Cloud | Proprietary | Open API |
| **Customizability** | ✅ High | ❌ Low | 🟡 Medium | ✅ High |

---

## 💡 Literature Conclusion
While existing research provides excellent singular models for deepfake detection, there is a significant gap in **unified multimodal systems** that can provide a cohesive forensic story across text, audio, and images. The **Pinnacle Finals Suite** fills this gap by integrating research-proven transformer backends with a real-time 3D engine, pushing forensic analysis from simple detection into immersive digital archeology.
