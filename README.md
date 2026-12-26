### 2026年12月26日
## 人类史上第一个将显存爆到如此地步来运行先进大模型的个人玩家分享
### 作为AMD粉丝，使用全3a主机，一套20年初的配置，时隔7年宝刀未老，强上大模型，打破6g显存不能上大模型的说法
### 系统：Windows 10 22h2


## 🛠️ 配置如下：
> [!TIP]
> ### CPU：amd r5-3600
> ### GPU：rx 5600xt 6g 矿卡
> ### 内存：DDR4 2666普条 8g*2  超频到3600实现对其zen2的FCLK，电压1.35，超频到CL16
> ### 主板：B450m 使用老版本bios（微码1.0.0.3ab）实现越狱pcie 4.0，实现和5600xt显卡的满血pcie 4.0*16通讯，方便爆显存
> ### koboldcpp加载全部显卡层，使用纯显卡模式搭配pcie 4.0 的通讯来使用qwen3.8去审查27b大模型

> [!NOTE]
> ### 最终实现，使用koldcpp，在win10下运行vulkan的ai推演，强上黑科技Huihui-Qwen3.8-27B-abliterated-Swift-1.5-GSQ-RCO-IQ3_XXS.gguf，并且开启32k上下文
> ### 奇迹般将显存爆到11.8/14g的占用，并且稳定运行不崩溃，这只是一张6g显卡!而且还是AMD的二手矿卡！
> ### 生成速度：一口气扔32k上下文时，读取 10.43token/s,生成速度达到3.84token/s
> ### 平时对话的生成速度：CtxLimit:3292/24576, Init:0.15s, Processed:935 in 45.06s (20.75T/s), Generated:2048/2048 in 466.00s (4.39T/s)
> ### 最终如图🖼️

### December 26, 2026
## Sharing from the First Individual Enthusiast in Human History to Push VRAM Limits This Far to Run an Advanced LLM
### As an AMD fan running an all-AMD (3A) rig—a setup from early 2020 that still packs a punch 7 years later, brute-forcing a large model and shattering the myth that 6GB VRAM can't run LLMs
### OS: Windows 10 22H2


## 🛠️ Specs:
> [!TIP]
> ### CPU: AMD R5-3600
> ### GPU: RX 5600 XT 6GB (ex-mining card)
> ### RAM: DDR4 2666MHz standard sticks (8GB × 2), overclocked to 3600MHz CL16 at 1.35V to achieve a 1:1 sync with Zen 2's FCLK
> ### Motherboard: B450M, running an older BIOS version (AGESA 1.0.0.3ab) to unlock PCIe 4.0, enabling full-speed PCIe 4.0 ×16 communication with the RX 5600 XT to facilitate VRAM spillover
> ### KoboldCpp Setup: Offloading all GPU layers in pure GPU mode, leveraging PCIe 4.0 bandwidth to run the uncensored Qwen 3.8 27B large model

> [!NOTE]
> ### Final Achievement: Using KoboldCpp to run AI inference via Vulkan on Windows 10, brute-forcing the bleeding-edge Huihui-Qwen3.8-27B-abliterated-Swift-1.5-GSQ-RCO-IQ3_XXS.gguf model with a 32K context window enabled.
> ### Miraculously pushed VRAM + shared memory usage to 11.8/14GB and ran it stably without crashing—all on a 6GB graphics card, and a used AMD mining card at that!
> ### Generation Speed (Full 32K Prompt Dump): Prompt processing at 10.43 tokens/s, text generation at 3.84 tokens/s.
> ### Generation Speed (Regular Chat): CtxLimit:3292/24576, Init:0.15s, Processed:935 in 45.06s (20.75T/s), Generated:2048/2048 in 466.00s (4.39T/s)
> ### Final result as shown below 🖼️


<img width="1920" height="1037" alt="5600xt爆显存跑32k速度" src="https://github.com/user-attachments/assets/b080451f-7026-4b42-a95f-4f7cd2fcb2cf" />
<img width="1920" height="1031" alt="5600xt爆显存跑24k速度" src="https://github.com/user-attachments/assets/0fbf1faf-4210-4a85-92ab-18d59d4df6e9" />
<img width="909" height="570" alt="配置" src="https://github.com/user-attachments/assets/330af250-020e-43c0-aa82-b849daf43d19" />

