# 1. Overview: 

Engineered an Edge-AI vision system on Raspberry Pi 4 using a custom Yocto Linux distribution, featuring an INT8-quantized MobileNetV2 model optimized via Quantization-Aware Training (QAT) for TensorFlow Lite inference, integrated with V4L2 video pipelines and MQTT for real-time cloud telemetry.

# 2. Video Outline: 
[Final Project Video - YouTube](https://youtu.be/UMRM5D8mKnc)

In this video a demonstration of the Edge-AI vision system on Raspberry Pi 4 is presented. The custom yocto linux session is initialized on a MacBook terminal and the mqtt client web link is: https://www.hivemq.com/demos/websocket-client/ . 

5 different classes of dogs and cat are shown to be inferred by the quantized MobileNetV2 CNN model.

# 3. Challenges: 

* Maintaining Numerical Stability during INT8 Quantization:

The transition from MobileNetV3 to MobileNetV2 was driven by a critical failure in "Batch Normalization folding." In V3, custom layer annotations prevented the compiler from merging BN layers into Convolutions during quantization. This caused "gradient explosion" where weights slammed into extreme values, destroying accuracy. The challenge was identifying the architectural bottleneck and pivoting to a hardware-proven architecture (V2) that natively supports the TFMOT (TensorFlow Model Optimization) toolchain.

* Zero-Latency Pipeline Synchronization:

GStreamer operates on its own internal clock and threading model, while TFLite inference is CPU-intensive. Bridging the two without causing frame-buffer overflows or memory leaks was difficult. I had to implement a "drop=true" mechanism in the appsink and carefully manage the mapping/unmapping of GstBuffers to ensure that the inference engine always processed the most recent "live" frame without stalling the video pipeline.

* Headless Networking & DNS Resolution in Minimal Linux:

On a custom Yocto image, typical "plug-and-play" networking tools (like NetworkManager) are often absent to save space. Debugging a "Lookup Error" in the MQTT client required deep-diving into the /etc/ configuration stack—manually configuring wpa_supplicant for Wi-Fi authentication and ensuring udhcpc correctly populated resolv.conf to enable global DNS resolution for cloud brokers.


# 4. Lessons Learned: 

* Hardware-Software Co-design:

You cannot treat an AI model as a black box in embedded systems. The model architecture must be chosen based on the underlying hardware's ability to fold layers and execute specific operations (like depthwise convolutions) in quantized space.

* Optimization is a Training Strategy, Not a Post-Process: 

Post-training quantization often fails for complex vision tasks. I learned that Quantization-Aware Training (QAT) —where the model "learns" the rounding errors during the fine-tuning phase— is essential for maintaining professional-grade accuracy on edge devices.

* The Power of Custom Build Systems (Yocto): 

Using a general-purpose OS (like Raspberry Pi OS) is fine for prototyping, but for an embedded career, mastering Yocto is vital. It taught me how to manage package dependencies, handle license compliance, and optimize the kernel for specific hardware peripherals.

* The Criticality of Debug Logging: 

In a headless environment, the console and syslog are your only eyes. I learned to implement tiered logging (DEBUG, INFO, ERROR) across the C++ application and the MQTT transmission layer to quickly isolate whether a failure was due to hardware (camera disconnected), network (DNS failure), or software (logic error).

* Standardization over "State-of-the-Art": 

While MobileNetV3 is "newer," MobileNetV2 is the industry gold standard for INT8 deployment because of its mature toolchain support. In professional firmware engineering, choosing the reliable, well-supported path often yields a better product than chasing the newest unproven research paper.
