# Տնային․ ռոբոտների մասին տեսանյութեր և որոշման ծառեր

1. Արխիվն ամբողջությամբ բացիր մեկ թղթապանակում։
2. VS Code-ում կամ Jupyter-ում բացիր `Homework_Robotics_DecisionTrees.ipynb`։
3. Notebook-ն արդեն ունի հաշվարկված արդյունքներ։ Կոդը նորից գործարկելու համար ընտրիր Python kernel, անհրաժեշտության դեպքում տեղադրիր requirements.txt-ի գրադարանները և աշխատեցրու վերևից ներքև։
4. `raw_snapshot.json`-ը պահիր notebook-ի կողքին։ `REFRESH = False` դեպքում տվյալները ցանցից նորից չեն հավաքվում։ `REFRESH = True`-ով կարող ես կրկնել իրական հավաքումը։ Այդ դեպքում արդյունքները կարող են փոխվել։

Թեմա՝ robotics։ Հարթակ՝ Internet Archive։ Տնայինի PDF-ը թույլ է տալիս այլ հարթակ ընտրել։ API բանալի պետք չէ։ Սա YouTube-ից հավաքված տվյալ չէ։ Մեկ տողը մեկ սկզբնական վիդեոֆայլ ունեցող Archive item է։ `downloads`-ը Archive-ի հանրաճանաչության հաշվիչն է, ոչ YouTube-ի դիտումները։

## Կցված բովանդակություն

- Notebook՝ հավաքում, մաքրում, հատկանիշներ, dummy encoding, classifier, regressor, գնահատում և հայերեն բացատրություններ։
- robotics_videos.csv՝ իրական 202 տեսանյութի աղյուսակ։
- raw_snapshot.json, search_response.json՝ հավաքված API պատասխաններ՝ վերարտադրելիության համար։
- classification_metrics.csv, regression_metrics.csv, test_predictions.csv, summary.json՝ հաշվարկված արդյունքներ։
- decision_tree.pdf, confusion_matrix.png՝ գծապատկերներ։

## Ստացված արդյունքները

Training՝ 151, test՝ 51 տեսանյութ։ Training-ի downloads մեդիան՝ 89։ Class 1 = downloads > 89։
Classifier test accuracy՝ 68.63%, baseline՝ 49.02%։ Balanced accuracy՝ 68.54%, baseline՝ 50%։
Regressor MAE՝ 5097.35, median baseline MAE՝ 5390.65։ Մեծ MAE-ն ցույց է տալիս, որ քանակի կանխատեսումը դեռ թույլ է։
Ծառի պարամետրերը ընտրված են training-ի ներսում cross-validation-ով։ Test-ը չի օգտագործվել ընտրության համար։

Սա փոքր, ոչ ներկայացուցչական ընտրանքի վրա արդյունք է։ Այն չի ապացուցում ապագա հաջողության ճշգրիտ կանխատեսում։ Notebook-ի վերջում կան սահմանափակումները և ինքնուրույն փորձեր։

Հանձնարարության ուսումնական նպատակի համար անցիր բջիջներով, հասկացիր առաջին բաժանման կանոնը, փոխիր մեկ հատկանիշ և վերջնական եզրակացությանը ավելացրու քո դիտարկումները։
