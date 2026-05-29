# AI代码智评教育智能体代码
## 🛠️ 技术细节
- **模型架构**: 基于 `Qwen2ForCausalLM` 适配（兼容 DeepSeek-V2/Qwen2 系列）。
- **推理引擎**: RKLLM-Runtime (针对 Rockchip NPU 加速优化)。
- **量化方案**: INT8 量化，利用 NPU 6TOPS 算力实现毫秒级响应。
- **Prompt 模板**: 适配 `<｜User｜>` / `<｜Assistant｜>` 标准格式。

## ⚖️ 许可证与免责声明
- **代码部分**: 采用 **MIT License** 开源。
- **模型部分**: 模型权重及相关协议请遵循 [DeepSeek](https://github.com/deepseek-ai/DeepSeek-V2/blob/main/LICENSE) / 阿里巴巴 [Qwen](https://github.com/QwenLM/Qwen2/blob/main/LICENSE) 官方开源协议。
- **声明**: 本项目仅供学术研究与工程演示参考，不承担任何由此产生的法律责任。
