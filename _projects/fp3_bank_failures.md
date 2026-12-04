---
name: "Fewer Bank Failures, Bigger Shocks"
tools: [Python, pandas, vega-lite]
image: assets/pngs/fp3_bank_failures.png
description: An interactive look at every U.S. bank failure from 2012 to 2026, using FDIC data. By Chenglin Chu, Jiehong Zhang, Terry Hu and Zijian Chen.
custom_js:
  - vega.min
  - vega-lite.min
  - vega-embed.min
  - justcharts
---

# Fewer Bank Failures, Bigger Shocks: 15 Years of U.S. Bank Failures

**By Chenglin Chu, Jiehong Zhang, Terry Hu and Zijian Chen** · IS 445 Final Project, Fall 2026

Most people never think about their bank failing. When it does happen, the process is usually quiet. State or federal regulators close the bank, almost always on a Friday (130 of the 135 failures in our data). The Federal Deposit Insurance Corporation (FDIC) then steps in, and in most cases it arranges for another, healthier bank to take over the accounts. In **125 of the 135 failures** in our data, the FDIC handled it this way (a "purchase and assumption"), so customers simply woke up on Monday with a new bank name. Deposits are protected too: [FDIC insurance covers up to $250,000 per depositor, per bank, for each type of account](https://www.fdic.gov/resources/deposit-insurance/understanding-deposit-insurance).

We looked at every bank failure the FDIC recorded from January 2012 to July 2026. If you only count failures, the story looks like steady good news: failures fell from 51 in 2012 to just a handful a year. But counting banks is not the whole story. When we look at **how much money was inside** the banks that failed, a very different picture appears.

## Counting banks vs. counting dollars

The chart below is the center of our story. The two bar charts at the top show the same 15 years in two ways. On the left is the **number** of banks that failed each year. On the right is the **total assets** of those banks: roughly, all the loans, bonds and cash a bank holds, which tells you how big it is. Below them, every circle is one failed bank. Circles that are higher and larger were bigger banks. The vertical axis jumps by a factor of 10 at each line, because the biggest bank here is more than 50,000 times larger than the smallest.

**Try it:** hover over any circle to see the bank's name, city and size. Click a year in the left bar chart to highlight that year's banks (double-click to clear). Use the **"Highlight a state"** menu under the chart to see one state's history.

<vegachart schema-url="{{ site.baseurl }}/assets/json/bank_failures_main.json" style="width: 100%"></vegachart>

The left chart shows a crisis slowly ending. The 2008 financial crisis left many weak banks behind, and they kept failing for years. In fact, **93 of the 135 failures (69%) happened in just 2012–2014**. After that, failures dropped to a few per year, and in 2018, 2021 and 2022 not a single bank failed.

The right chart tells the opposite story. Most years are so small they barely show up, and then 2023 towers over everything else. Only 5 banks failed that year, but together they held about **$532 billion** in assets. If you click 2023 in the left chart, you can see why: three huge orange circles sit far above every other bank in the picture.

## Three banks outweighed all the others

Those three circles are Silicon Valley Bank, Signature Bank and First Republic Bank, which all failed within about seven weeks in the spring of 2023. The chart below puts their size next to every other failure in our data, added together.

<vegachart schema-url="{{ site.baseurl }}/assets/json/bank_failures_big3.json" style="width: 100%"></vegachart>

Each of the three giants was bigger on its own than the other **132 failed banks combined** ($40.2 billion), and together they were about **13 times larger**. These were not small-town banks. Silicon Valley Bank served many tech startups and their investors. When worried customers pulled their money out in a matter of days, the bank could not keep up. A later [review by the Federal Reserve](https://www.federalreserve.gov/publications/review-of-the-federal-reserves-supervision-and-regulation-of-silicon-valley-bank.htm) concluded that the bank's own leaders failed to manage its risks, and that supervisors did not fully see how vulnerable it had become as it grew. In other words, the quiet years before 2023 did not mean the risk had disappeared. It had become concentrated in a few very large banks.

## Where the banks failed

Bank failures were not spread evenly across the country. The map below colors each state by how many of its banks failed. Hover over a state to see its numbers.

<vegachart schema-url="{{ site.baseurl }}/assets/json/bank_failures_map.json" style="width: 100%"></vegachart>

Banks failed in 35 states and Puerto Rico, but three states stand out: **Illinois (21), Georgia (18) and Florida (15)**. Together they account for 54 failures, or 40% of the total, and 11 of Illinois's failures were in Chicago alone. Most of these were small community banks. The typical (median) failed bank had about **$117 million** in assets, and 126 of the 135 had less than $1 billion. That is why the map and the dollar chart look so different: the states with the most failures are not where the biggest losses happened. California and New York had only a few failures each, but they were home to the three 2023 giants.

## Who pays when a bank fails?

When a bank fails, the FDIC usually loses money: the failed bank's loans and other assets are worth less than what it owes depositors. That loss is covered by the Deposit Insurance Fund, which, according to the [FDIC](https://www.fdic.gov/resources/deposit-insurance/understanding-deposit-insurance), is funded by insurance premiums that banks themselves pay and by interest the fund earns. The FDIC estimates the total cost of the failures in our data at about **$41 billion**, and Silicon Valley Bank and First Republic alone account for about $34 billion of it.

But size is not the only thing that matters. The chart below compares the cost of each failure to the size of the bank.

<vegachart schema-url="{{ site.baseurl }}/assets/json/bank_failures_cost_rate.json" style="width: 100%"></vegachart>

For the smallest banks, the typical cost was about **21 cents for every dollar** of assets. For the two giants that have a cost estimate, it was about **8 cents**. Our data cannot tell us why, but one possible reason is that a small bank's loans are often concentrated in one local area or one kind of lending, so when they go bad, less can be recovered. (Only two banks are in the largest group, so that number should be read with care.)

## What it all means

From 2012 to 2026, America's bank failures changed shape. The long tail of the 2008 crisis was a story of **many small banks**, concentrated in places like Illinois, Georgia and Florida. 2023 was a story of **a few enormous ones**. Looking at just one of these measures would miss half the picture. A year with only five failures can matter far more than a year with fifty. For ordinary depositors, the takeaway is reassuring but worth knowing: even in the biggest failures, insured deposits up to $250,000 were protected, and in most cases another bank took over the accounts.

## About the data

- **Main dataset:** FDIC, [BankFind Suite: Bank Failures & Assistance Data](https://banks.data.fdic.gov/bankfind-suite/failures). We downloaded the "Summary of Results" table on November 17, 2026. It has 135 rows, one for each bank failure from January 20, 2012 to July 17, 2026. We used the failure date, city and state, total assets (`QBFASSET`), total deposits (`QBFDEP`), estimated cost to the FDIC (`COST`) and how the failure was handled (`RESTYPE1`). The FDIC reports dollar amounts in thousands, which we converted to millions and billions.
- **Caveats:** `COST` is the FDIC's *estimated* loss and can change over time. Signature Bank's cost is listed as 0 in this file, so we left it out of the cost chart. One failure (Doral Bank, 2015) was in Puerto Rico and does not appear on the map.
- **Map shapes:** U.S. state boundaries from the [vega-datasets `us-10m.json` file](https://cdn.jsdelivr.net/npm/vega-datasets@v1.29.0/data/us-10m.json).
- **Background sources:** [FDIC, *Understanding Deposit Insurance*](https://www.fdic.gov/resources/deposit-insurance/understanding-deposit-insurance) and [Federal Reserve, *Review of the Federal Reserve's Supervision and Regulation of Silicon Valley Bank* (April 2023)](https://www.federalreserve.gov/publications/review-of-the-federal-reserves-supervision-and-regulation-of-silicon-valley-bank.htm).
- **Possible next step:** the FDIC's [historical bank data](https://banks.data.fdic.gov/bankfind-suite/historical), which counts all insured banks by state and year, could turn these counts into failure *rates*.
- **How we made the charts:** we cleaned the data with pandas in Python and wrote each chart as a vega-lite specification (the same JSON format Altair produces). The main chart grew out of the linked Altair dashboard we built in Part 2. The full code is in the notebook linked below.

<!-- these are written in a combo of html and liquid -->

<div class="left">
{% include elements/button.html link="https://github.com/KK-zhang132/KK-zhang132.github.io/blob/main/data/fdic_bank_failures_2012_2026.csv" text="The Data" %}
</div>

<div class="right">
{% include elements/button.html link="https://github.com/KK-zhang132/KK-zhang132.github.io/blob/main/python_notebooks/fp3_bank_failures.ipynb" text="The Analysis" %}
</div>
