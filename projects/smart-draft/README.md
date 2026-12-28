# Smart Draft Assistant

![Rust](https://img.shields.io/badge/Rust-A13D12?style=flat-square&logo=rust&logoColor=white)
![Tauri](https://img.shields.io/badge/Tauri-27576A?style=flat-square&logo=tauri&logoColor=white)
![React](https://img.shields.io/badge/React-087EA4?style=flat-square&logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![ONNX](https://img.shields.io/badge/ONNX-005CED?style=flat-square&logo=onnx&logoColor=white)

[Source code](https://github.com/Fedodor/Draft) · [Windows test run](https://github.com/Fedodor/Draft/actions/runs/52188593697) · [Timing data](latency.json)

A desktop companion that reads a live Dota 2 draft, ranks the available heroes and explains its choices. The main window shows the factors behind each suggestion. A compact overlay keeps the shortlist visible while the player picks.

<p align="center">
  <img src="picks.png" alt="Desktop picks view showing teams and three recommendations" width="62%">
  <img src="overlay.png" alt="Compact overlay with the same three recommendations" width="31%">
</p>

The Windows UI test captured these screens with a simulated six-pick draft. The percentage beside a hero is a priority score. It does not estimate the probability of winning.

## What does ONNX inference cost here?

I measured the round trip from the desktop webview to the Rust recommendation engine and back. The test requested five results from a pool of up to 15 candidates. Each configuration ran once to warm up before the timed calls.

| Search mode | Timed calls per configuration | Median with ML off | Median with ML on |
| --- | ---: | ---: | ---: |
| Shortlist | 5 | 7.1 ms | 38.1 ms |
| Lookahead with opponent responses | 3 | 8.7 ms | 55.7 ms |

These numbers describe a single Windows CI development build with a small sample. They exclude cold start and screen rendering. [Timing implementation](https://github.com/Fedodor/Draft/blob/69f4ab9/scripts/ui_smoke.ps1#L451-L483)

## Why the default stays deterministic

The separate [model evaluation](https://github.com/Fedodor/Draft#model-quality) reports inference ROC-AUC of 0.5122 on 10,213 held-out matches. The release threshold is 0.60. Enabling this model makes recommendations slower without meeting the quality requirement, so the app keeps it opt-in.
