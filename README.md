# דוגמת הספאם · מפגש 9 · קורס ההעשרה באריאל

ריפו לדוגמה ממפגש 9 (16.12.2026): משווים שלושה מודלים מול baseline, בוחרים אחד, קוראים מה הוא אמר על 30 הודעות, ובונים עמוד תוצאות אחד.

השאלה: האם ההודעה הזו היא ספאם?

זו דוגמה ללמד איך בוחרים מודל ואיך קוראים את מה שהוא אומר, לא פרויקט לקורס. הנתונים כאן הם טקסט, ולא טבלת מספרים.

## מה יש כאן

- הפרומפטים, לפי הסדר, ומה בודקים אחרי כל אחד: [prompts.md](prompts.md).
- הנתונים: הקובץ `data/sms_spam.csv`, ‏5,574 הודעות SMS באנגלית, ‏747 מהן ספאם. בכל שורה שתי עמודות: הטקסט (text), והאם זה ספאם (spam, כן או לא).
- העמוד שנבנה במפגש: `docs/index.html`, שמתפרסם דרך GitHub Pages.

## מקור הנתונים

המאגר SMS Spam Collection של Almeida ו-Hidalgo, מתוך UCI Machine Learning Repository, ברישיון CC BY 4.0. הקישור: https://archive.ics.uci.edu/dataset/228/sms+spam+collection

## סביבת פייתון

```bash
# Setup (one time)
python3 -m venv venv_sms-spam-demo
source venv_sms-spam-demo/bin/activate
pip install -r requirements.txt

# Run
source venv_sms-spam-demo/bin/activate
jupyter notebook
```

בווינדוס, שורת ההפעלה היא `venv_sms-spam-demo\Scripts\activate`.
