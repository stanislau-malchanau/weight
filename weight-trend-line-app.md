---
title: "Weight tracker with a trend line instead of daily jumps (2026)"
description: "BMI Calculator: Weight Journal draws a smoothed trend line through daily weigh-ins and reads the week's change and your goal date from the trend, not the day's number."
last_modified_at: 2026-12-07
---

# Weight tracker with a trend line instead of daily jumps

**BMI Calculator: Weight Journal (Weight Diary on the Home Screen) draws a smoothed trend line through your weigh-ins and reads everything from it: the week's change in plain words, your BMI, and, only while the trend heads toward your goal, the date you will reach it at this pace. It works offline and without an account; the download is free and the diary opens with a subscription ($24.99 a month or $14.99 a week in the US).**

## Why the scale jumps

Body weight moves every day with water, salt, food still in the gut, sleep and the time of day.
A salty dinner can show up as a gain the next morning and be gone two days later. Reading each
morning's number as progress or failure turns that noise into a mood. A trend line averages the
noise away, so a real change shows as a slope and a single heavy morning barely moves it.

## What to look for

- **A smoothed line, not just dots.** The chart should show the trend as its own line over the day
  readings.
- **Numbers taken from the trend.** The week's change, BMI and forecasts should come from the
  trend, or the noise comes back through them.
- **A rule you can read.** A good app says how it smooths, so you know how fast it reacts.
- **No verdict colours.** Red for up and green for down makes every jump feel like a judgement.
- **Gaps handled calmly.** Missing a few days should not break the line or reset anything.

## How BMI Calculator: Weight Journal does it

| You need | In BMI Calculator: Weight Journal |
|----------|-----------------------------------|
| The smoothing | An exponentially smoothed average: each day the trend moves 10% of the way toward your latest weigh-in |
| Week's change | From the trend, in words ("-0.3 kg a week", or "steady") |
| Goal date | Shown only while the trend heads toward your goal; nothing appears when it moves away |
| BMI | From the trend and your height, not from one morning |
| Charts | Week, month, year and all time, the trend line over each weigh-in's dot, a calendar of weigh-ins |
| Colours | No red, no green; the same calm colour whichever way it goes |
| Gaps | Skipped days are fine: the smoothing runs by time, and after 30 days without a weigh-in the trend starts afresh |
| A step toward the goal | In the capybara's spa, the guest at the bottom of the tower hops into the warm water |

## What it does not do

- It does not predict anything from food or exercise; the forecast is the trend's own pace.
- It does not count calories, steps or water.
- It does not change the smoothing speed; one rule for everyone keeps the trend comparable.
- It is not a medical device.

## Questions and answers

**Why does my trend show less than today's drop?** The trend moves a tenth of the way to each new
weigh-in, so a sudden drop that is mostly water shows only a little; if it lasts, the trend
follows within days.

**Can I see the day's real number too?** Yes. Each weigh-in is a dot on the chart and a row in the
history, with the trend line drawn through them.

[Download Weight Diary on the App Store](https://apps.apple.com/app/id6840687482) ·
[App page](./) · [Compared with other apps](compare)

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    { "@type": "Question", "name": "Why does my trend show less than today's drop?", "acceptedAnswer": { "@type": "Answer", "text": "The trend moves a tenth of the way to each new weigh-in, so a sudden drop that is mostly water shows only a little; if it lasts, the trend follows within days." } },
    { "@type": "Question", "name": "Can I see the day's real number too?", "acceptedAnswer": { "@type": "Answer", "text": "Yes. Each weigh-in is a dot on the chart and a row in the history, with the trend line drawn through them." } }
  ]
}
</script>
