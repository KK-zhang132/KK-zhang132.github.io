---
name: "HW5: When and Where Bigfoot Is Reported"
tools: [Python, Altair, vega-lite]
description: Two interactive Altair plots of the BFRO Bigfoot sighting reports, made in Python and exported to vega-lite.
custom_js:
  - vega.min
  - vega-lite.min
  - vega-embed.min
  - justcharts
---

# When and Where Bigfoot Is Reported

For this homework I used the **BFRO Bigfoot reports** dataset (`bfro_reports_fall2022.csv`). Each row is one report sent to the Bigfoot Field Researchers Organization, with the date, season, state, county, location and a report class. **Class A** means the person says they clearly saw something. **Class B** means indirect evidence, like sounds or footprints. **Class C** means a second-hand story. I made both plots in Python with Altair, saved them as vega-lite JSON, and embedded them below.

## Plot 1: Reports per year, by season

<vegachart schema-url="{{ site.baseurl }}/assets/json/bfro_reports_by_year.json" style="width: 100%"></vegachart>

**What it shows.** This stacked bar chart counts Bigfoot reports for each year from 1950 to 2018. Each bar is split by the season of the sighting. Reports were rare before the 1970s, rose in the late 1970s, and then jumped around 2000, with a peak of 241 reports in 2004. After about 2012 the numbers drop again. Summer (1,394 reports) and fall (1,129) together make up about two thirds of all dated reports, while spring (613) and winter (586) are much smaller. This fits the idea that more people are hiking, camping and hunting outdoors in those seasons.

**Design choices.** The year is encoded on the x-axis as a temporal position, and the number of reports is encoded as bar length on the y-axis, because position and length are the easiest channels to compare. Season is encoded with color, a nominal variable, so I used a categorical scheme with one distinct hue per season instead of a sequential ramp. I picked colors that match common season associations so the legend is easy to remember: green for spring, gold for summer, rust orange for fall, and blue for winter (gray for the few "Unknown" seasons). I checked these four colors with a color-blindness simulator so the neighboring pairs stay distinguishable. The seasons are stacked in calendar order so the bars read the same way every year.

**Data transformations.** In the notebook I read the CSV from its GitHub URL. The `date` column is stored as text, so I converted it to a pandas timestamp with `pd.to_datetime` and pulled out the year. About 950 reports have no date, so I dropped them, and I kept only 1950-2018 because there are only a few scattered reports before 1950 (the oldest is from 1869). I also built a `year_ts` timestamp column so Altair could treat the year as temporal data. Finally, I grouped the data by year, season and class with `groupby(...).size()`, so the chart only needs about 500 summary rows instead of every report.

## Plot 2: Where the reports come from

<vegachart schema-url="{{ site.baseurl }}/assets/json/bfro_reports_map.json" style="width: 100%"></vegachart>

**What it shows.** This map places every geolocated Class A and Class B report as a dot on a map of the United States (Alaska and Hawaii are moved below the lower 48 by the Albers USA projection). The Pacific Northwest stands out right away: Washington has the most reports on the map (498), and the dots follow the forests of the Cascades. There are also dense clusters in Florida, California, Ohio and Illinois, while the Great Plains and the desert Southwest are almost empty. Class A and Class B reports are mixed together in most places, so no region seems to have only "clear" sightings.

**Design choices.** Location is encoded with position (longitude and latitude on an Albers USA projection), which is the natural encoding for geographic data. The report class is a nominal variable, so I encoded it with color using two clearly different hues: rust orange for Class A (direct sightings) and blue for Class B (indirect evidence). Orange and blue stay easy to tell apart for people with the most common types of color blindness. The state shapes are a light neutral gray with white borders so they stay in the background and do not compete with the dots. The dots are small and partly transparent, so dense areas look darker instead of turning into a solid blob.

**Data transformations.** I kept only reports that have both latitude and longitude and a year between 1950 and 2018. I removed Class C because there are only 30 of those second-hand reports, which keeps the map focused on the two main classes. I also dropped 3 reports whose longitude is clearly a typo (for example, a Washington report placed far out in the Pacific Ocean), leaving 3,764 reports on the map. For the tooltip, I used a regular expression to remove the "Report 12345:" prefix from each title. I also rounded the coordinates to three decimals and kept only the columns the chart uses, which makes the exported JSON file much smaller.

## Interactivity

Both plots are interactive beyond pan and zoom. In **Plot 1**, you can **click a season in the legend** to highlight it while the other seasons fade out (shift-click selects more than one). This makes it much easier to follow a single season over time, because in a stacked chart only the bottom layer normally has a flat baseline. The **"Report class" dropdown** filters the bars to Class A, B or C only, so you can see whether the 2000s boom is driven by clear sightings or by indirect evidence. Hovering a bar shows a **tooltip** with the exact count. In **Plot 2**, the **"From year" and "To year" sliders** filter the dots to a time window, which shows how the map fills in over the decades. The **"Season" dropdown** shows one season at a time, and **clicking a class in the legend** highlights only Class A or only Class B. Hovering any dot shows the state, county, year, season and the short title of the report, so a reader can explore individual stories behind the pattern.

## The Data & The Analysis

<div class="left">
{% include elements/button.html link="https://github.com/UIUC-iSchool-DataViz/is445_data/blob/main/bfro_reports_fall2022.csv" text="The Data" %}
</div>

<div class="right">
{% include elements/button.html link="https://github.com/KK-zhang132/KK-zhang132.github.io/blob/main/python_notebooks/hw5_bigfoot_reports.ipynb" text="The Analysis" %}
</div>
