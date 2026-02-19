# Voice Agent Test Audio Files

测试场景 1-5 使用的音频文件。

## 目录结构

```
test-audio-files/
├── raw/
│   ├── 8khz/          # 8kHz PCM (μ-law 格式)
│   │   ├── 01_angry_greeting_real_8khz.raw
│   │   ├── 02_question_what_now_real_8khz.raw
│   │   ├── 03_tell_location_real_8khz.raw
│   │   ├── 04_accept_refund_real_8khz.raw
│   │   └── 05_goodbye_real_8khz.raw
│   └── 24khz/          # 24kHz PCM (原始格式)
├── oga/                # OGG/OGA 格式
│   ├── 01_angry_greeting_real.oga
│   ├── 02_question_what_now_real.oga
│   ├── 03_tell_location_real.oga
│   ├── 04_accept_refund_real.oga
│   └── 05_goodbye_real.oga
├── opus/               # Opus 格式
│   ├── 01_angry_greeting.opus
│   ├── 02_question_what_now.opus
│   ├── 03_tell_location.opus
│   ├── 04_accept_refund.opus
│   └── 05_goodbye.opus
└── wav/                # WAV 格式 (转换后)
```

## 场景说明

| 文件 | 场景 | 用户内容 | 情绪 |
|------|------|---------|------|
| 01_* | 场景1 | 你怎么填的地址啊？... | 愤怒 (8-10) |
| 02_* | 场景2 | 哎呀，算了算了... | 冷静 (5-7) |
| 03_* | 场景3 | 我在那阳光小区... | 告知位置 |
| 04_* | 场景4 | 好的，我接受... | 接受 |
| 05_* | 场景5 | 谢谢，再见 | 道别 |

## 格式

- **raw/8khz**: 8kHz, 16-bit, mono, μ-law 格式
- **raw/24khz**: 24kHz, 24-bit, mono, PCM 格式
- **oga**: OGG Vorbis 格式
- **opus**: Opus 格式
- **wav**: 16-bit, mono, WAV 格式

## 使用方法

```bash
# 播放 8kHz raw 文件
ffplay -f u8 -ar 8000 -ac 1 01_angry_greeting_real_8khz.raw

# 转换 raw 到 WAV
ffmpeg -f u8 -ar 8000 -ac 1 -i 01_angry_greeting_real_8khz.raw output.wav

# 播放 OGA 文件
ffplay 01_angry_greeting_real.oga
```

## 来源

这些音频文件用于测试 Voice Order Agent 的不同场景。
