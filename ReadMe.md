![No Big Deal · Avatar head detection with RF-DETR Nano](.github/readme/cv.svg)

I trained **RF-DETR Nano** in [Roboflow](https://roboflow.com/) to locate avatars’ heads in screenshots from [No Big Deal on Roblox](https://www.roblox.com/games/18112334178/No-Big-Deal). The model predicts a bounding box for one class, `cabeca`.

## Validation results

| mAP@50 | Precision | Recall |
| :---: | :---: | :---: |
| **93.9%** | **93.4%** | **92.5%** |

These are the reported validation metrics for **TreinamentoFinal · v9** on **828 images**. The split also includes 412 held-out test images. Scores for that test set are not reported here.

## What the model sees

![Example of predicted boxes around avatar heads in a Roblox screenshot](Exemplos/Screenshot_3.png)

[Second example](Exemplos/Screenshot_4.png) &nbsp; · &nbsp; [Third example](Exemplos/Screenshot_5.png) &nbsp; · &nbsp; [Browse all screenshots](Exemplos/)

## Dataset

I used **4,136 screenshots**. The preprocessing pipeline applied auto-orientation, resized the frames to **640 × 345** and converted them to grayscale.

| Split | Images | Purpose |
| :--- | ---: | :--- |
| Training | 2,896 | Fit the model |
| Validation | 828 | Measure performance during development |
| Test | 412 | Reserve images for a separate evaluation |

The [model directory](Modelos/) contains the `.pt`, `.onnx` and `.engine` files. The [examples](Exemplos/) let you inspect the predictions without running a model.

<details>
<summary><strong>Em português</strong></summary>

Treinei o **RF-DETR Nano** para localizar a cabeça de avatares em imagens do jogo No Big Deal. A classe se chama `cabeca`. Das 4.136 imagens, usei 2.896 para treino, 828 para validação e 412 para teste.

Na validação, a versão 9 atingiu **93,9% de mAP@50**, **93,4% de precisão** e **92,5% de revocação**. Os exemplos acima mostram as detecções no próprio jogo.

</details>

---

[João Victor Brandini](https://github.com/Stawyn) · [LinkedIn](https://www.linkedin.com/in/joaovictorbrandini/)
