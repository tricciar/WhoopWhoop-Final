# How Do I Train and Sleep Across the Year?
Thomas Ricciardelli

I wanted to see how my routine changes through the year as a lacrosse
player at Notre Dame. I started with all the workouts I logged, took a
closer look at lacrosse, and then checked what happened to my sleep on
different kinds of training days.

My summer was quieter for lacrosse, but I still logged plenty of other
workouts. In winter/spring I played lacrosse more often, while fall
sessions were typically longer. I also logged more sleep in
winter/spring than in summer, even with the busier lacrosse schedule.

I start with my overall workout habits, then look at how lacrosse
changed month to month and year to year. I finish by comparing my sleep
across the seasons and around individual training days.

## The data I used

I matched workouts to their WHOOP cycle using the cycle start time. My
export had 1,010 eligible recorded days and 1,171 matched workouts,
including 498 labeled Lacrosse. I grouped days into fall
(September–November), summer (June–August), and winter/spring
(December–May), my lacrosse season.

## 1. What did my overall workout routine look like?

### Which workouts did I log?

I counted Lacrosse, Golf, and the generic WHOOP label Activity
separately, and grouped the rest together. I made a table with one row
per training block and one column per workout group. Then I divided by
each block’s total and reshaped the table for the chart.

<div id="fig-workout-mix">

<img src="README_files/figure-commonmark/fig-workout-mix-output-1.png"
data-fig-alt="Lacrosse makes up most of winter/spring workouts. Summer has much more golf than lacrosse."
alt="Lacrosse makes up most of winter/spring workouts. Summer has much more golf than lacrosse." />

Figure 1: Percentage of logged workouts by activity label and training
block.

</div>

In summer, I logged 92 golf sessions and 21 lacrosse sessions. In
winter/spring, lacrosse alone accounted for 381 of my 608 workouts.
Summer had a different mix of activities, even though I was logging less
lacrosse.

### What time did I usually work out?

I split the workout start time to get the hour. Then I counted the
sessions that started before noon, between noon and 6 p.m., or at 6 p.m.
or later.

<div id="fig-workout-start-times">

<img
src="README_files/figure-commonmark/fig-workout-start-times-output-1.png"
data-fig-alt="The noon to 6 p.m. bar is the tallest, followed by before noon and then 6 p.m. or later."
alt="The noon to 6 p.m. bar is the tallest, followed by before noon and then 6 p.m. or later." />

Figure 2: Each session counts once, based on when it started.

</div>

Most sessions started between noon and 6 p.m. That was 736 out of 1,171
workouts, or about 63%.

### Did I take it easier on low-recovery days?

I used my morning WHOOP recovery scores to put days into three groups.
Low is 0–33%, middle is 34–66%, and high is 67–100%. I counted days with
any logged workout, including workouts other than lacrosse.

<div id="fig-workout-frequency">

<img
src="README_files/figure-commonmark/fig-workout-frequency-output-1.png"
data-fig-alt="Workout rates were about 60 percent on low-recovery days, 65 percent on middle days, and 75 percent on high-recovery days."
alt="Workout rates were about 60 percent on low-recovery days, 65 percent on middle days, and 75 percent on high-recovery days." />

Figure 3: Share of recorded days with any logged workout, grouped by
morning recovery.

</div>

I logged a workout on 60% of low-recovery days and 75% of high-recovery
days. When I did work out, the median total was 89 minutes on low days
and 92 minutes on high days. The bigger difference was how often I
worked out.

## 2. What changed when I looked at lacrosse specifically?

I compared the number of lacrosse days with the number of recorded days
in each block. This gives me a fairer comparison when the blocks cover
different numbers of days.

<div id="fig-lacrosse-frequency">

<img
src="README_files/figure-commonmark/fig-lacrosse-frequency-output-1.png"
data-fig-alt="Lacrosse was logged on 36 percent of fall days, 6 percent of summer days, and 57 percent of winter/spring days."
alt="Lacrosse was logged on 36 percent of fall days, 6 percent of summer days, and 57 percent of winter/spring days." />

Figure 4: Share of recorded days with at least one lacrosse session.

</div>

I logged lacrosse on 57% of winter/spring days, 36% of fall days, and 6%
of summer days. Even after accounting for the number of recorded days, I
logged the most time in winter/spring: about 6.6 hours per seven
recorded days, compared with 4.2 in fall and 0.5 in summer.

### How long and how hard were those sessions?

<div id="fig-lacrosse-length">

<img
src="README_files/figure-commonmark/fig-lacrosse-length-output-1.png"
data-fig-alt="The fall box is centered at 72.5 minutes, summer at 52 minutes, and winter/spring at 59 minutes."
alt="The fall box is centered at 72.5 minutes, summer at 52 minutes, and winter/spring at 59 minutes." />

Figure 5: Session lengths by training block. Individual outliers are
omitted from the chart.

</div>

The median fall session lasted 72.5 minutes, compared with 59 minutes in
winter/spring and 52 minutes in summer.

<div id="fig-lacrosse-strain">

<img
src="README_files/figure-commonmark/fig-lacrosse-strain-output-1.png"
data-fig-alt="Longer lacrosse sessions tend to have higher strain, with overlap between the three training blocks."
alt="Longer lacrosse sessions tend to have higher strain, with overlap between the three training blocks." />

Figure 6: Each dot is one session. The chart stops at 250 minutes so the
main cluster is easier to see. The one longer session is still included
in the summary.

</div>

Fall also had the highest overall median WHOOP strain at 12.25, compared
with 10.1 in winter/spring. I checked sessions in the same
45-to-75-minute range because fall sessions were typically longer.

Within that range, the median strain was 10.35 in fall and 10.2 in
winter/spring. The difference looks smaller when I compare sessions of
similar length.

### When did my lacrosse workload peak?

I broke the same workload numbers down by month to see when I played the
most. Each point combines that month across the years in my export.

<div id="fig-lacrosse-monthly">

<img
src="README_files/figure-commonmark/fig-lacrosse-monthly-output-1.png"
data-fig-alt="Lacrosse time peaks in April at 7.7 hours per seven recorded days, drops in summer, and rises again in September and October."
alt="Lacrosse time peaks in April at 7.7 hours per seven recorded days, drops in summer, and rises again in September and October." />

Figure 7: Logged lacrosse hours per seven recorded days, grouped by
calendar month.

</div>

April was my busiest month at 7.7 hours per seven recorded days. The
rate stayed below one hour in each summer month, then climbed again in
September and October. I had 27 recorded December days and no sessions
labeled lacrosse on those days.

### How often did I log more than one lacrosse session in a day?

I counted days with at least two sessions, then divided by the number of
days when I played lacrosse in each block.

<div id="fig-lacrosse-multiple-sessions">

<img
src="README_files/figure-commonmark/fig-lacrosse-multiple-sessions-output-1.png"
data-fig-alt="Multiple sessions were logged on about 23 percent of fall lacrosse days, 18 percent of summer days, and 29 percent of winter/spring days."
alt="Multiple sessions were logged on about 23 percent of fall lacrosse days, 18 percent of summer days, and 29 percent of winter/spring days." />

Figure 8: The percentage uses lacrosse days as the denominator for each
block.

</div>

I had multiple sessions on 79 of 277 winter/spring lacrosse days, or
about 29%. The rate was 23% in fall and 18% in summer. Playing on more
days and logging extra sessions on some of those days both contributed
to my winter/spring totals.

### How did my spring workload change over the years?

I compared January through May across years so that each point uses the
same months. I again measured lacrosse hours per seven recorded days,
since I had a different number of records each year.

<div id="fig-lacrosse-spring-years">

<img
src="README_files/figure-commonmark/fig-lacrosse-spring-years-output-1.png"
data-fig-alt="Spring lacrosse workload dipped from 5.3 hours in 2023 to 3.7 in 2024, then rose to 8.6 in 2025 and 9.0 in 2026."
alt="Spring lacrosse workload dipped from 5.3 hours in 2023 to 3.7 in 2024, then rose to 8.6 in 2025 and 9.0 in 2026." />

Figure 9: January through May of each year, scaled to seven recorded
days.

</div>

The rate was about 5.3 hours in spring 2023, 3.7 in 2024, 8.6 in 2025,
and 9.0 in 2026. Spring 2024 had only 73 recorded days, so that year’s
number represents a smaller part of the season.

## 3. What happened to my sleep around different kinds of training days?

### How much did I usually sleep in each season?

Across all recorded days, my median night of sleep was 6 hours 54
minutes in fall, 6 hours 41 minutes in summer, and 7 hours 9 minutes in
winter/spring. I wanted to see what happened around a particular
training day, too.

<div id="fig-sleep-by-season">

<img
src="README_files/figure-commonmark/fig-sleep-by-season-output-1.png"
data-fig-alt="The median is highest in winter and spring, although sleep times overlap across the three blocks."
alt="The median is highest in winter and spring, although sleep times overlap across the three blocks." />

Figure 10: WHOOP-recorded time asleep, grouped by the date I woke up.
Individual outliers are omitted from the figure.

</div>

### Did I sleep more or less after training?

I matched each day to the next calendar morning in the sleep records.
This gave me two nights for each training day: the night before and the
night after. I only used exact next-day matches, so a gap in the export
wouldn’t turn into a comparison across several days.

<div id="fig-sleep-after-training">

<img
src="README_files/figure-commonmark/fig-sleep-after-training-output-1.png"
data-fig-alt="Changes in sleep vary by training block and workout type. Fall lacrosse days show the largest drop."
alt="Changes in sleep vary by training block and workout type. Fall lacrosse days show the largest drop." />

Figure 11: Median change in sleep minutes from the night before to the
night after a training day. A value below zero means less sleep the
following night.

</div>

There were 979 matched day pairs. After fall lacrosse days, the median
change was about 22 minutes less sleep. In winter/spring, the difference
was only 7 minutes less. Summer went the other way, but that result came
from just 17 lacrosse days. Things like class, travel, and workout
timing could also explain some of the differences.

### How did sleep length line up with morning recovery?

I grouped my nights by hours asleep and compared the WHOOP recovery
score recorded the morning I woke up.

My median recovery score was 38% after nights under six hours, 60% after
six to under seven hours, and 68% after seven hours or more. WHOOP uses
information about sleep as one input to its recovery score, so part of
this pattern may come from how the score is calculated. [How WHOOP
calculates
Recovery](https://developer.prod.whoop.com/docs/whoop-101/#recovery)

### How did recovery look the morning after different workouts?

I matched each day to the following morning’s WHOOP recovery score. On
days with more than one workout, I used the label of the longest
session. If two sessions tied, I used the earlier one. I kept Lacrosse,
Golf, and WHOOP’s generic Activity label separate, and grouped the
remaining workout labels together.

<div id="fig-recovery-by-workout">

<img
src="README_files/figure-commonmark/fig-recovery-by-workout-output-1.png"
data-fig-alt="Median next-morning recovery was 55 percent after lacrosse, 67 after golf, 56 after Activity, 53 after other workouts, and 67 after days with no workout logged."
alt="Median next-morning recovery was 55 percent after lacrosse, 67 after golf, 56 after Activity, 53 after other workouts, and 67 after days with no workout logged." />

Figure 12: Next-morning WHOOP recovery by the longest logged workout of
the previous day.

</div>

My median next-morning recovery was 55% after lacrosse (318 days) and
67% after golf (95 days). It was 56% after days labeled Activity, 53%
after other workouts, and 67% after days with no workout logged. The
workout mix changed across seasons, so differences in my schedule and
sleep could also play a role.

## What I learned

Looking at all my workouts changed how I read the lacrosse numbers. In
summer I shifted toward other activities. In winter/spring I played
lacrosse more often, sometimes logged multiple sessions a day, and slept
longer on a typical night. Fall stood out for longer lacrosse sessions
and a bigger drop in sleep after days I played.

Source data: my December 2026 WHOOP export.
