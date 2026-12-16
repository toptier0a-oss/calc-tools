# Calc Tools

Two free, single-page calculators. No accounts, no tracking of inputs, no external dependencies.

| Path | Tool | Language |
| --- | --- | --- |
| [`/`](https://toptier0a-oss.github.io/calc-tools/) | Landing page | EN |
| [`/freelance-rate/`](https://toptier0a-oss.github.io/calc-tools/freelance-rate/) | Freelance Rate Calculator — reverse-engineers the hourly rate needed to fund a target take-home income | EN |
| [`/furusato-tax/`](https://toptier0a-oss.github.io/calc-tools/furusato-tax/) | ふるさと納税 控除上限シミュレーター — estimates the donation ceiling that keeps the out-of-pocket cost at ¥2,000 | JA |

## Structure

```
index.html            landing page
404.html              not-found page
freelance-rate/       English calculator
furusato-tax/         Japanese calculator
.nojekyll             serve files as-is (no Jekyll processing)
robots.txt, sitemap.xml
```

## Running locally

Any static server from the repository root, for example:

```sh
python3 -m http.server 8000
```

Then open <http://localhost:8000/>.

## Notes

Both tools provide planning estimates, not tax or financial advice.
