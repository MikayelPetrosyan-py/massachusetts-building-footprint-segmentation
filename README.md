# Massachusetts Buildings — Building Footprint Segmentation

Օդային պատկերներում շենքերի պիքսելների սեգմենտավորում U-Net և ResNet34 encoder-ով։ Հիմնական notebook-ն է `building_footprint_segmentation.ipynb`։

## Արդյունք

Պահված գնահատման արդյունքներում ամբողջական test պատկերների գլոբալ IoU-ն **69.63%** է, Dice-ը՝ **82.09%**, precision-ը՝ **81.21%**, recall-ը՝ **82.99%**, pixel accuracy-ն՝ **93.26%**։ Test split-ը ունի 10 ամբողջական tile։ Per-image IoU-ի միջինը 68.53% է, նվազագույնը՝ 63.09%, առավելագույնը՝ 74.85%։

### Massachusetts test օրինակ

Առաջին նկարը ցույց է տալիս սկզբնական օդային պատկերը, ground-truth mask-ը, կանխատեսված mask-ը և building probability map-ը։

![Massachusetts building mask prediction and probability map](<Screenshot 2026-12-27 211158.png>)

### Yerevan custom պատկերի inference

Պահված արդյունքի համաձայն `yerevan.png`-ը 1001 × 1572 է։ Կանխատեսված building coverage-ը 24.04% է, inference-ը տևել է 3.58 վայրկյան տվյալ run-ում։ Ground-truth mask չկա, ուստի այս պատկերի accuracy չի հաշվարկվել։ Սա որակական ցուցադրում է։

![Yerevan inference notebook screenshot](<Screenshot 2026-12-27 210600.png>)

## Ինչ է արվել

1. Ստուգվել են 151 image-mask զույգերը, չափերը, ընթեռնելիությունը և duplicate-ները։ Պահված ստուգմամբ անվավեր mask-եր կամ duplicate պատկերներ չկան։
2. RGB mask-երը փոխարկվել են binary target-ի։ Սևը ֆոն է, սպիտակը՝ շենք։
3. 1500 × 1500 պատկերները կտրտվել են 256 × 256 patch-երի։ Stride-ը 224 է, overlap-ը՝ 32 պիքսել։ Մեկ tile-ից ստացվում է 49 patch։ Ընդհանուրն է 6713 train, 196 validation և 490 test patch։
4. Train augmentation-ում կիրառվել են horizontal/vertical flip, 90 աստիճանի պտույտ, brightness/contrast փոփոխություն և հազվադեպ Gaussian blur։
5. Կառուցվել է մեկ ելքային ալիքով U-Net՝ ResNet34 encoder-ով և ImageNet նախնական կշիռներով։ Կորուստը BCE և Dice loss-ի հավասար խառնուրդն է։ Օպտիմիզատորը AdamW է։ Կիրառվել են learning-rate scheduler և early stopping։
6. Հաշվվել են IoU, Dice, precision, recall, accuracy և confusion matrix։
7. Կատարվել է patch-level և ամբողջական tile-երի test գնահատում, per-image error map, ինչպես նաև custom պատկերի կանխատեսում։

## Ինչը դեռ չի արվել և կարևոր սահմանները

- Notebook-ի `fit_model(...)` կանչը մեկնաբանված է։ `training_history.csv`-ում կա 14 epoch, մինչ config-ում նշված է 20 առավելագույն epoch։ Պատմության լավագույն validation IoU-ն 63.32% է 9-րդ epoch-ում։ Checkpoint-երը կան տեղային պանակում, սակայն ուսուցման կանչը նոր clone-ում ինքնաբերաբար չի կատարվի։
- `outputs/best_model.pth` և `outputs/last_model.pth`-ը չեն ուղարկվում GitHub։ Յուրաքանչյուրը մոտ 93 MB է։ Մոդելը գնահատելու համար պետք է միացնել training բջիջը կամ առանձին տրամադրել `best_model.pth`-ը։
- Պահված `config.json`-ը նշում է CUDA և AMP, իսկ notebook-ի որոշ inference ելքերում device-ը CPU է։ Notebook-ի ելքերը տարբեր run-երից են։ Inference-ի վայրկյանները կախված են run-ի սարքից։
- Yerevan նկարի համար ground-truth չկա։ Այդ փորձարկումից այլ քաղաքի վրա model-ի accuracy կամ generalization չի հաստատվում։
- Արդյունքը raster mask է։ GIS polygon-ներ կամ քարտեզային կոորդինատներով արտահանում այս notebook-ում չկա։ Cross-validation, առանձին threshold tuning և production API նույնպես չեն արվել։
- Raw տվյալները և TIFF/PNG imagery-ն repository-ում չեն ներառվում։ Ներբեռնելուց կամ վերաբաշխելուց առաջ ստուգիր Kaggle-ի տվյալների օգտագործման պայմանները։

## Գործարկում

Ներբեռնիր [Massachusetts Buildings Dataset-ը Kaggle-ից](https://www.kaggle.com/datasets/balraj98/massachusetts-buildings-dataset)։ Extract արա այնպես, որ notebook-ի կողքին լինեն `png/train`, `png/train_labels`, `png/val`, `png/val_labels`, `png/test` և `png/test_labels` պանակները։ Notebook-ը օգտագործում է PNG տարբերակը։

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
jupyter lab
```

Նոր clone-ում notebook-ի checkpoint բեռնելու բջիջը կպահանջի `outputs/best_model.pth`։ Ուսուցման համար գտիր `fit_model(...)` կանչի մեկնաբանված հատվածը և միացրու այն մինչև checkpoint բեռնելը։ Training-ը կարող է երկար տևել, հատկապես CPU-ի վրա։

## Պանակների կառուցվածք

```text
building_footprint_segmentation.ipynb
README.md
requirements.txt
metadata.csv
label_class_dict.csv
Screenshot 2026-12-27 211158.png   # Massachusetts test prediction panels
Screenshot 2026-12-27 210600.png   # Yerevan inference example
config.json
final_metrics_comparison.csv
full_image_results.csv
training_history.csv
test_patch_metrics.csv
png/                                # download separately from Kaggle
tiff/                              # download separately from Kaggle
outputs/                            # created locally when training/inference runs
```

## Տվյալների աղբյուր և մեջբերում

- [Kaggle dataset](https://www.kaggle.com/datasets/balraj98/massachusetts-buildings-dataset)
- [University of Toronto dataset page](https://www.cs.toronto.edu/~vmnih/data/)
- Volodymyr Mnih, *Machine Learning for Aerial Image Labeling*, PhD thesis, University of Toronto, 2013.

Նախագծի notebook-ը նախատեսված է հետազոտական ու ուսումնական ցուցադրման համար։

