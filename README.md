# Network Intrusion Detection System (MobileNetV2)

This project decides whether a network connection is **Normal** or an **Attack**.
It uses MobileNetV2, a pretrained deep learning model, fine-tuned on the NSL-KDD dataset.

## How it works

Each connection is turned into 30 numbers, scaled from 0 to 1.
The numbers become a small 6 x 6 grey image, enlarged to 96 x 96 x 3.
MobileNetV2 gives the probability of an attack.
The app raises an alarm when the probability is above 20%.

## Results on the NSL-KDD test data (22,544 connections, 20% alarm limit)

| Accuracy | Precision | Recall | F1 score |
|---|---|---|---|
| 81.93% | 95.75% | 71.43% | 81.82% |

The model still misses about 29% of attacks. The test data includes attack types that are not in the training data.

## Dataset

NSL-KDD: https://github.com/defcom17/NSL_KDD
The notebook downloads it automatically.

## How to run

Open the notebook in Google Colab and choose **Runtime > Run all**. A GPU runtime is faster.
Then open the gradio.live link printed by the deployment cell. It works while the Colab session is running.
