![Frames per second for YOLOv8 to v12 on Raspberry Pi 5, Jetson Nano and Jetson Orin Nano](docs/images/overview.png)

# YOLO on Edge Devices

Benchmark scripts behind a peer-reviewed study of real-time object detection on small computers.

> Shalash, O.; Khatab, E.; El-Agamy, A.; Elmokadem, L.; Abouelsaad, Y.; Zaki, J.; El-Sayed, M.; Said, H. **[Benchmarking YOLOv8–YOLOv12 for Real-Time Object Detection on Single-Board Computers](https://www.mdpi.com/2504-4990/8/7/204).** *Machine Learning and Knowledge Extraction* 2026, 8(7), 204.

A robot or smart camera often has to detect objects on a board that costs less than a laptop. The study asks which YOLO generation and size stays usable there, and what a GPU changes.

## What the study found

![Measured FPS by board and model size](docs/images/edge-fps.png)

| Best FPS at the highest power mode | nano | small | medium | large | extra-large |
|---|---:|---:|---:|---:|---:|
| Raspberry Pi 5, CPU | 2.88 | 1.20 | 0.49 | 0.35 | 0.20 |
| Jetson Nano, GPU | 2.92 | 2.08 | 1.21 | 0.97 | 0.58 |
| Jetson Orin Nano, GPU | 13.20 | 12.87 | 11.30 | 9.29 | 7.63 |

- **The GPU decides it.** Every Raspberry Pi 5 result here is below 3 FPS. The Orin Nano is the only board shown that passes 10.
- **Size costs less on the faster board.** From nano to extra-large, the best result falls about 14× on the Pi and less than 2× on the Orin Nano.
- **Newer is not always faster.** On the Orin Nano, YOLOv8n and YOLOv10n lead; YOLOv12n is slower than both.

<sub>Table and chart: Tables 7, 9 and 11 of the paper, reused under CC BY 4.0. Each cell is the fastest of YOLOv8 to v12 at that size. The paper also covers Raspberry Pi 4, Jetson CPU modes, LattePanda, memory, load time and power.</sub>

## What is in this repository

This is the CPU benchmarking code, reorganized so it runs from the repository root. The GPU scripts are in a [co-author's repository](https://github.com/LoayElmokadem/YOLO_Research_Scripts_GPU).

| Script | Measures |
|---|---|
| `benchmark_model_load_time.py` | Time to load the weights |
| `benchmark_latency.py` | Preprocess, inference and postprocess time per image |
| `benchmark_resources.py` | CPU, memory, latency and FPS together |
| `benchmark_disk_io.py` | Disk reads and writes |
| `benchmark_iou.py` | Best-match overlap between predictions and labels |
| `validate_model.py` | Precision, recall and mAP through Ultralytics |

**Recorded runs.** `results/` holds raw output from a Cortex-A76 board, for YOLOv8 to v11. Average latency was 4.0 s per image for YOLO11m, 5.1 s for YOLO11l and 10.1 s for YOLO11x. `results/logs/reference/test.log` is a failed run, kept as recorded.

**Not here:** YOLOv12 output and the raw Jetson and LattePanda logs. Use the paper for those numbers.

## Run it

```bash
git clone https://github.com/Ysm-wld/YOLO-Edge-Device-Benchmarks.git
cd YOLO-Edge-Device-Benchmarks
python3 -m venv .venv
source .venv/bin/activate            # Windows: .venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
unzip data/archives/coco128.zip -d data   # Windows: Expand-Archive data/archives/coco128.zip -DestinationPath data

bash benchmarks/run_all.sh           # full YOLO11n suite, logs to results/logs/generated/
python benchmarks/benchmark_latency.py    # or one benchmark at a time
```

Ultralytics downloads model weights on first use. FPS is 1000 divided by total latency in milliseconds ([details](docs/fps_calculation.md)). For board temperature and clock checks, see the [Raspberry Pi commands](docs/raspberry_pi_commands.md).

## Read the numbers with care

- **Accuracy files are a sanity check, not a result.** They use COCO128, 128 images taken from COCO's training split, so scores run high. The paper quotes published COCO val2017 accuracy instead.
- **IoU ignores class and missed objects.** It scores each prediction against its nearest label only.
- **Speed depends on the setup.** Temperature, power mode, runtime version and background load all change FPS.

## Credits

Original benchmark scripts and board runs: **Ahmed El-Agamy**. Repository organization and documentation: **Yasmin Walid**, whose part in the paper was literature review, data interpretation, visualization, and review and editing.
