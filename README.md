<p align="center">
  <a href="https://play.google.com/store/apps/dev?id=7086930298279250852" target="_blank">
    <img alt="KBY-AI: face recognition, liveness detection, and ID verification SDKs" src="https://github-production-user-asset-6210df.s3.amazonaws.com/125717930/246971879-8ce757c3-90dc-438d-807f-3f3d29ddc064.png" width=500/>
  </a>  
</p>

# Fire and Smoke Detection SDK for CCTV (Linux and Docker)

This repository demonstrates the KBY-AI Fire and Smoke Detection SDK, which turns existing CCTV cameras into an early warning system. It is delivered as a prebuilt Docker image.

Fires often start in quiet, low-traffic areas such as electrical rooms, loading docks, and storage areas. By detecting smoke and flames in camera footage, the SDK helps teams at warehouses, industrial sites, and logistics hubs respond sooner. It can be customized to meet your specific requirements.

## Quick Start

Pull and run the prebuilt Docker image:

```bash
sudo docker pull kbyai/fire-smoke-detection:latest
sudo docker run -v ./license.txt:/home/openvino/kby-ai-fire/license.txt -p 8081:8080 -p 9001:9000 kbyai/fire-smoke-detection:latest
```

## Resources

- 🆔 **ID Document Liveness Detection (Linux):** [Try Here](https://web.kby-ai.com)   <span><img src="https://github.com/kby-ai/.github/assets/125717930/bcf351c5-8b7a-496e-a8f9-c236eb8ad59e" alt="badge" width="36" height="20"></span>
- 🤗 **Hugging Face:** [Visit Here](https://huggingface.co/kby-ai)  
- 📚 **Products & Resources:** [Browse Here](https://github.com/kby-ai/Product)  
- 🛟 **Help Center:** [Read Here](https://docs.kby-ai.com)  
- 💼 **KYC Verification Demo (Android):** [Check It Out](https://github.com/kby-ai/KYC-Verification-Demo-Android)  
- 🙋‍♀️ **Docker Hub:** [Explore Here](https://hub.docker.com/r/kbyai/fire-smoke-detection)  

## NIST FRTE Evaluation

KBY-AI's face recognition algorithm is ranked among the top performers in the NIST Face Recognition Technology Evaluation (FRTE) 1:1, formerly known as FRVT. See the [NIST FRTE 1:1 report](https://pages.nist.gov/frvt/html/frvt11.html).

![KBY-AI results in the NIST FRTE 1:1 evaluation, 2024-12-20](https://github.com/user-attachments/assets/16b4cee2-3a91-453f-94e0-9e81262393d7)

## Try the API

### Online Demo

Try the KBY-AI Fire and Smoke Detection SDK in the [online demo](https://huggingface.co/spaces/kby-ai/FireSmokeDetection).
 ![Fire and smoke detection example](https://github.com/user-attachments/assets/28f04d35-090b-4d34-864d-100b6a9374da)

### Postman

  You can test the API with Postman using these endpoints:
  - Image file: send a `POST` request to `http://127.0.0.1:8081/fire`.
  - Base64-encoded image: send a `POST` request to `http://127.0.0.1:8081/fire_base64`.
  ![Fire and smoke detection example](https://github.com/user-attachments/assets/8518eb28-23a6-451c-8610-79a5ad560f28)

## SDK License

This SDK requires a license for each machine it runs on.

This code shows how to activate the SDK with your license key:

https://github.com/kby-ai/Fire-Smoke-Detection-Docker/blob/e2f68c88839d0c21a77d8b54d58802bcca01df5b/app.py#L17-L28

To request a license, send us the machine code returned by the `getMachineCode` function:

🧙 **Email:** [contact@kby-ai.com](mailto:contact@kby-ai.com)</br>
🧙 **Telegram:** [@kbyaisupport](https://t.me/kbyaisupport)</br>
🧙 **WhatsApp:** [+1 (334) 840-2323](https://wa.me/+13348402323)</br>
🧙 **Discord:** [KBY-AI Community](https://discord.gg/dRQgmnEDR)</br>

## How to Run

### 1. System Requirements

  - CPU: 2 cores or more (Recommended: 2 cores)
  - RAM: 4 GB or more (Recommended: 8 GB)
  - HDD: 4 GB or more (Recommended: 8 GB)
  - OS: Ubuntu 20.04 or later
  - Dependencies: ncnn 2024.12.26

### 2. Setup and Test

  - Clone the repository:
    ```bash
    git clone https://github.com/kby-ai/Fire-Smoke-Detection-Docker.git
    ```
    ```bash
    cd Fire-Smoke-Detection-Docker
    ```
  - Build the Docker image:
    ```bash
    sudo docker build --pull --rm -f Dockerfile -t kby-ai-fire:latest .
    ```
  - Get the machine code:
    ```
    sudo docker run -e LICENSE="xxxxx" kby-ai-fire:latest
    ```
  - Send us the machine code to receive your license key.
    ![Fire and smoke detection example](https://github.com/user-attachments/assets/a6ca197d-43a7-4177-952b-9ebdbaeb0164)
  - Replace the contents of `license.txt` with the license key you received from KBY-AI.
  - Run the Docker container:
    ```bash
    sudo docker run -v ./license.txt:/home/openvino/kby-ai-fire/license.txt -p 8081:8080 -p 9001:9000 kby-ai-fire:latest
    ```
    ![Fire and smoke detection example](https://github.com/user-attachments/assets/f241d982-48f8-4a71-b4b3-cfac8778388e)

  - Test the API with Postman using these endpoints:
    Image file: send a `POST` request to `http://{xx.xx.xx.xx}:8081/fire`.  
    Base64-encoded image: send a `POST` request to `http://{xx.xx.xx.xx}:8081/fire_base64`.

### 3. Run the Gradio Demo

  - Install Gradio
    Make sure the required dependencies are installed.
    Gradio requires Python 3.7 or later.
    Install Gradio with pip:
    ```bash
    pip install -r requirements.txt
    ```
  - Run the demo:
    ```bash
    cd gradio
    python demo.py
    ```
  - Open the demo at `http://127.0.0.1:9000`.
