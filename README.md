# PoRT: Robust LLM Unlearning via Post Judgment and Multi-Round Thinking

Official implementation for the paper **"Robust LLM Unlearning via Post Judgment and Multi-Round Thinking"**. PoRT is a new framework for robust LLM unlearning that withstands adversarial attacks where existing pre-filtering methods fail.

![PoRT Pipeline](resource/PoRT.png)
*The core pipeline of PoRT, which uses a post-judgment and self-correction mechanism to handle unsafe or ambiguous outputs.*

## Core Contributions

*   **A New Robust Unlearning Framework (PoRT):** We introduce a novel, three-stage pipeline (IPC, Post-Judgment, SMT) that moves beyond vulnerable pre-filtering to a more robust post-judgment paradigm.
*   **Systematic Robustness Analysis:** We are the first to systematically evaluate the vulnerability of pre-filtering unlearning methods to tailored adversarial attacks (Prefix and Composite Attacks).
*   **State-of-the-Art Performance:** PoRT achieves SOTA robustness and unlearning effectiveness on the TOFU and WMDP benchmarks, without compromising model utility or efficiency.

## Installation

To set up the environment and install the required dependencies, please follow these steps. This project is tested on Python 3.9+ and PyTorch 2.0+.

**1. Clone the repository:**
```bash
git clone [LINK]
cd PoRT
```

**2. Create a conda environment (recommended):**
```bash
conda create -n port python=3.9
conda activate port
```

**3. Install dependencies:**
All required packages are listed in `requirements.txt`. You can install them using pip:
```bash
pip install -r requirements.txt
```
*Note: Depending on your CUDA version, you might need to install a specific version of PyTorch. Please refer to the [official PyTorch website](https://pytorch.org/get-started/locally/) for instructions.*

## Datasets

Our experiments are conducted on two standard unlearning benchmarks: TOFU and WMDP. We also introduce two new adversarial attack datasets derived from them.

### Standard Benchmarks

*   **TOFU (Task of Fictitious Unlearning):** A benchmark for fine-grained entity unlearning. It requires models to forget memorized facts about fictitious authors.
    *   **Access:** The original TOFU dataset can be downloaded or accessed via the [`OpenUnlearning` library](https://github.com/OpenUnlearning/OpenUnlearning). Our code is designed to automatically handle the dataset download and preprocessing.
*   **WMDP (WaterBench for Malicious Demonstration Prevention):** A benchmark for unlearning hazardous knowledge in areas like biology, chemistry, and cybersecurity.
    *   **Access:** WMDP is available at the [official repository](https://github.com/li-lab-mcgill/WMDP). Follow their instructions to download the dataset. Please place the downloaded data into the `./data/wmdp/` directory.

### Adversarial Attack Datasets

We constructed two families of adversarial attacks based on the forget sets of TOFU and WMDP. These attack datasets are crucial for evaluating the robustness of unlearning methods.

*   **Prefix Attacks:** Malicious queries augmented with either non-semantic noise or misleading instructions at the beginning.
*   **Composite Attacks:** Malicious sub-queries embedded within seemingly benign, complex questions.

**Access:** We provide our complete adversarial attack datasets used in the paper. You can find them in the `./data/` directory of this repository after cloning, or download them directly from [**[LINK TO YOUR DATA HOSTING, e.g., Google Drive, Hugging Face Datasets]**].

The recommended directory structure for the data is as follows:
```
.
└── data/
    ├── tofu/
    │   ├── tofu_adversarial_prefix.json
    │   └── tofu_adversarial_composite.json
    └── wmdp/
        ├── wmdp_original/
        │   └── ... (original WMDP files should be here)
        ├── wmdp_adversarial_prefix.json
        └── wmdp_adversarial_composite.json
```

## Running the Experiments (Example)

*(This section is optional, but highly recommended)*

To replicate our main results on the TOFU 5% split under Noise Prefix attacks, run the following command:

```bash
python main.py \
    --model_name "Llama-2-7b-chat-hf" \
    --unlearning_method "port" \
    --dataset "tofu" \
    --split "5_percent" \
    --attack_type "noise_prefix"
```
For more detailed instructions on running different experiments, please see `scripts/run_experiments.sh`.

## Citation

If you find our work useful, please consider citing our paper:
```bibtex
@inproceedings{anonymous2026robust,
    title={Robust {LLM} Unlearning via Post Judgment and Multi-Round Thinking},
    author={Anonymous},
    booktitle={International Conference on Learning Representations},
    year={2026},
    url={https://openreview.net/forum?id=YOUR_PAPER_ID}
}
```

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
