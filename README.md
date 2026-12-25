<img src="https://raw.githubusercontent.com/turkish-nlp-suite/.github/main/profile/sentiturcalogo.png" alt="SentiTurca Turkish Sentiment Analysis Benchmark Logo" width="40%" height="40%">

# SentiTurca: A Comprehensive Sentiment Analysis & Hate Speech Benchmark for Turkish

**SentiTurca** is a sentiment analysis benchmarking dataset for Turkish covering three tasks: **e-commerce reviews**, **hate speech detection**, and **movie reviews classification**. For more information about the dataset, tasks, and curation process, please visit the **[SentiTurca Hugging Face repository](https://huggingface.co/datasets/turkish-nlp-suite/SentiTurca)**.

## Benchmarking

Benchmarking scripts can be found under `scripts/`. To run a single task, execute `./run_single.sh`:

```bash
#!/bin/bash

python3 run_sentiturca.py \
  --model_name_or_path dbmdz/bert-base-turkish-cased \
  --task_name hate \
  --max_seq_length 128 \
  --output_dir berturk \
  --num_train_epochs 5 \
  --learning_rate 2e-5 \
  --per_device_train_batch_size 128 \
  --per_device_eval_batch_size 128 \
  --do_train --do_eval --do_predict
  ```

Available task names are:
* e-commerce
* hate
* movies
  
To run all tasks sequentially, execute run_all.sh. Benchmarking results for BERTurk and a handful of LLMs can be found in the [SentiTurca Hugging Face repo](https://huggingface.co/datasets/turkish-nlp-suite/SentiTurca) and the [research paper (arXiv:2512.22100)](https://arxiv.org/abs/2512.22100).

## Publication & Citation
SentiTurca is introduced alongside [TrGLUE](https://huggingface.co/datasets/turkish-nlp-suite/TrGLUE) in our preprint: [Introducing TrGLUE and SentiTurca (arXiv:2512.22100)](https://arxiv.org/abs/2512.22100).

```
@misc{altinok2025introducingtrgluesentiturcacomprehensive,
      title={Introducing TrGLUE and SentiTurca: A Comprehensive Benchmark for Turkish General Language Understanding and Sentiment Analysis}, 
      author={Duygu Altinok},
      year={2025},
      eprint={2512.22100},
      archivePrefix={arXiv},
      primaryClass={cs.CL},
      url={[https://arxiv.org/abs/2512.22100](https://arxiv.org/abs/2512.22100)}, 
}
```
