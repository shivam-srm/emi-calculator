# Credit Samadhaan EMI Calculator

Estimate your monthly loan payment in Indian rupees, compare repayment periods and download a month-by-month payment schedule. The calculator runs entirely in your browser and works offline.

![Desktop calculator showing the loan inputs and payment breakdown](docs/desktop.png)

## Run locally

Download [index.html](index.html) and open it in a modern browser, or clone the repository.

```bash
git clone https://github.com/shivam-srm/emi-calculator.git
cd emi-calculator
```

Open `index.html` directly. The HTML, CSS, JavaScript, logo and font are bundled in one file. No installation, build step or API key is required.

## Try it

1. Type a loan amount, annual interest rate and tenure, or adjust the sliders.
2. Switch between **Years** and **Months** to compare terms. The monthly EMI, total interest and payment chart update immediately.
3. Select **View repayment schedule** to see principal, interest, payment and remaining balance for each month. Choose **Download CSV** to open the schedule in a spreadsheet.
4. Select **Reset** to restore the example below.

| Example | Amount or term |
| --- | ---: |
| Loan amount | ₹25,00,000 |
| Annual interest rate | 8.5% |
| Tenure | 15 years (180 months) |
| Monthly EMI | ₹24,618 |
| Total interest | ₹19,31,328 |
| Total payment | ₹44,31,328 |

<details>
<summary>Mobile preview</summary>

<img src="docs/mobile.png" width="320" alt="Mobile view showing the monthly EMI above the loan controls">

</details>

## Calculation

For a fixed-rate loan with monthly payments on a reducing balance, the equated monthly instalment is

```text
EMI = P × r / (1 − (1 + r)^(-n))
```

- `P` is the amount borrowed, from ₹1,000 to ₹1 crore.
- `r` is the annual percentage rate divided by 1,200. The calculator accepts annual rates from 0% to 40%.
- `n` is the number of monthly payments, from 1 to 360.

At 0% interest, EMI equals `P / n`. Totals use the unrounded EMI. The summary rounds to whole rupees and the schedule reports paise, so multiplying the displayed EMI by the number of months may give a slightly different total.

Estimates exclude fees, insurance, prepayments and changes in the interest rate.

## Developer

[Shivam Rai](https://techwithshivam.in/) · [GitHub](https://github.com/shivam-srm)
