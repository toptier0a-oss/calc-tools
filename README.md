# Calc Tools

Nineteen free, single-page calculators. No accounts, no tracking of inputs, no external dependencies.

| Path | Tool | Language |
| --- | --- | --- |
| [`/`](https://toptier0a-oss.github.io/calc-tools/) | Landing page | EN |
| [`/freelance-rate/`](https://toptier0a-oss.github.io/calc-tools/freelance-rate/) | Freelance Rate Calculator — reverse-engineers the hourly rate needed to fund a target take-home income | EN |
| [`/freelance-tax-set-aside/`](https://toptier0a-oss.github.io/calc-tools/freelance-tax-set-aside/) | Freelance Tax Set-Aside Calculator — how much of each client payment to move into a tax savings account, what you can spend, and quarterly/yearly tax estimates | EN |
| [`/compound/`](https://toptier0a-oss.github.io/calc-tools/compound/) | Compound Interest Calculator — future value from monthly contributions, inflation-adjusted value, and the monthly amount needed to hit a savings goal | EN |
| [`/salary-to-hourly/`](https://toptier0a-oss.github.io/calc-tools/salary-to-hourly/) | Salary to Hourly Calculator — annual salary to hourly, daily, weekly, biweekly and monthly pay, with your real hours and weeks worked and the 1.5× overtime rate | EN |
| [`/work-hours/`](https://toptier0a-oss.github.io/calc-tools/work-hours/) | Work Hours / Time Card Calculator — clock-in and clock-out times per day to daily and weekly hours (decimal and H:MM) and weekly, biweekly and monthly pay; handles overnight shifts | EN |
| [`/overtime-pay/`](https://toptier0a-oss.github.io/calc-tools/overtime-pay/) | Overtime Pay Calculator — hourly rate plus overtime hours to time-and-a-half (1.5×) / double-time (2×) pay, weekly, biweekly and monthly totals, the extra overtime premium and the effective hourly rate | EN |
| [`/electricity-cost/`](https://toptier0a-oss.github.io/calc-tools/electricity-cost/) | Electricity Cost Calculator — appliance watts, hours per day and days per month to cost per hour, day, month and year, monthly kWh, seven currencies | EN |
| [`/furusato-tax/`](https://toptier0a-oss.github.io/calc-tools/furusato-tax/) | ふるさと納税 控除上限シミュレーター — estimates the donation ceiling that keeps the out-of-pocket cost at ¥2,000 | JA |
| [`/compound/ja/`](https://toptier0a-oss.github.io/calc-tools/compound/ja/) | 積立・複利シミュレーター — 毎月の積立から将来の資産額・実質価値・目標達成に必要な積立額を計算 | JA |
| [`/freelance-tedori/ja/`](https://toptier0a-oss.github.io/calc-tools/freelance-tedori/ja/) | フリーランス手取り計算機 — 売上から所得税・住民税・国保・年金・個人事業税を引いた手取り | JA |
| [`/mortgage-prepay/ja/`](https://toptier0a-oss.github.io/calc-tools/mortgage-prepay/ja/) | 住宅ローン繰上返済シミュレーター — 期間短縮型で短くなる期間と減る利息、手数料を引いた実質メリット | JA |
| [`/electricity-cost/ja/`](https://toptier0a-oss.github.io/calc-tools/electricity-cost/ja/) | 電気代計算機 — 家電の消費電力（W）と使用時間から1時間・1日・1か月・1年の電気代と月間使用量（kWh）を計算（目安単価31円/kWhは変更可能） | JA |
| [`/cooking-units/ja/`](https://toptier0a-oss.github.io/calc-tools/cooking-units/ja/) | 料理の計量換算 — 大さじ（15ml）・小さじ（5ml）・カップ（200ml）・合（180ml）とgを材料ごとの目安重量で相互換算（すりきり基準、小麦粉などはスプーンとカップで別アンカー） | JA |
| [`/recipe-scaler/ja/`](https://toptier0a-oss.github.io/calc-tools/recipe-scaler/ja/) | レシピの分量計算 — 基準の人数から作りたい人数への倍率で、材料すべての分量を一度に換算（大さじ・小さじは実用分数表示、g・ml・個・本・枚・合に対応） | JA |
| [`/tojeong-2027/`](https://toptier0a-oss.github.io/calc-tools/tojeong-2027/) | 2027 정미년 토정비결·신년운세 & 삼재 판독기 — 1900~2049 음양력 변환, 전통 144괘 풀이, 12개월 월별 운세, 삼재 판독 (재미·참고용) | KO |

## Structure

```
index.html            landing page
404.html              not-found page
freelance-rate/       English calculator
freelance-tax-set-aside/  English tax set-aside calculator
compound/             English compound interest calculator
salary-to-hourly/     English salary to hourly calculator
work-hours/           English work hours / time card calculator
overtime-pay/         English overtime pay calculator
electricity-cost/     English electricity cost calculator (watts to cost per hour/day/month/year)
compound/ja/          Japanese 積立・複利シミュレーター
furusato-tax/         Japanese calculator
freelance-tedori/ja/  Japanese フリーランス手取り計算機
mortgage-prepay/ja/   Japanese 住宅ローン繰上返済シミュレーター
electricity-cost/ja/  Japanese 電気代計算機
cooking-units/ja/    Japanese 料理の計量換算（大さじ・小さじ・カップ↔g/ml）
recipe-scaler/ja/    Japanese レシピの分量計算（人数分に材料をまとめて換算）
tojeong-2027/         Korean 2027 정미년 토정비결·신년운세 & 삼재 판독기
about/                about the site and how the tools work
privacy/              privacy policy (inputs never leave the browser, ad cookies)
contact/              contact page (toptier0a@gmail.com)
.nojekyll             serve files as-is (no Jekyll processing)
robots.txt, sitemap.xml, ads.txt (AdSense pub-3106721699398914)
```

## Running locally

Any static server from the repository root, for example:

```sh
python3 -m http.server 8000
```

Then open <http://localhost:8000/>.

## Notes

All tools provide planning estimates, not tax or financial advice. The compound interest pages
accept their inputs through the query string (`?i=&m=&r=&y=&inf=&g=&t=`, plus `c=` for currency
on the English page), so a scenario can be bookmarked or shared.
