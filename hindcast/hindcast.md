# Projection hindcast (2026-12-03T05:40:08+00:00)

## Sentinel-1 / Sentinel-2 / NISAR, by sensor: projected vs later planned (S1/S2 time-weighted; NISAR frames, the plan against itself)

Lead: days after the base plan's end. Same mode: also the same mode (S1: and polarization).

| sensor | platform | lead (d) | bases | precision | recall | precision, same mode | recall, same mode | p10 over bases (same mode) |
|---|---|---|---|---|---|---|---|---|
| nisar | all | (0, 30] | 15 | 99.1% | 98.5% | 92.5% | 91.9% | 90.0% |
| nisar | all | (30, 60] | 14 | 98.3% | 97.8% | 90.8% | 90.3% | 87.8% |
| nisar | all | (60, 90] | 13 | 97.7% | 97.0% | 89.4% | 88.8% | 85.1% |
| nisar | all | (90, 120] | 12 | 97.3% | 96.6% | 87.5% | 86.8% | 84.6% |
| sentinel-1 | all | (0, 30] | 70 | 90.8% | 83.1% | 90.1% | 82.5% | 74.6% |
| sentinel-1 | all | (30, 60] | 57 | 83.1% | 77.2% | 81.2% | 75.5% | 28.3% |
| sentinel-1 | all | (60, 90] | 48 | 74.5% | 68.9% | 71.5% | 66.1% | 17.7% |
| sentinel-1 | all | (90, 120] | 37 | 64.8% | 56.9% | 59.7% | 52.5% | 17.5% |
| sentinel-2 | all | (0, 30] | 135 | 93.2% | 90.4% | 93.2% | 90.4% | 80.1% |
| sentinel-2 | all | (30, 60] | 128 | 89.5% | 88.2% | 89.5% | 88.2% | 68.7% |
| sentinel-2 | all | (60, 90] | 123 | 84.2% | 82.3% | 84.2% | 82.3% | 50.9% |
| sentinel-2 | all | (90, 120] | 114 | 82.3% | 81.8% | 82.3% | 81.8% | 46.5% |

## Sentinel-1 / Sentinel-2 / NISAR, by platform: projected vs later planned (S1/S2 time-weighted; NISAR frames, the plan against itself)

Lead: days after the base plan's end. Same mode: also the same mode (S1: and polarization).

| sensor | platform | lead (d) | bases | precision | recall | precision, same mode | recall, same mode | p10 over bases (same mode) |
|---|---|---|---|---|---|---|---|---|
| nisar | NISAR | (0, 30] | 15 | 99.1% | 98.5% | 92.5% | 91.9% | 90.0% |
| nisar | NISAR | (30, 60] | 14 | 98.3% | 97.8% | 90.8% | 90.3% | 87.8% |
| nisar | NISAR | (60, 90] | 13 | 97.7% | 97.0% | 89.4% | 88.8% | 85.1% |
| nisar | NISAR | (90, 120] | 12 | 97.3% | 96.6% | 87.5% | 86.8% | 84.6% |
| sentinel-1 | S1A | (0, 30] | 13 | 93.5% | 95.1% | 93.0% | 94.6% | 86.7% |
| sentinel-1 | S1A | (30, 60] | 9 | 88.5% | 93.2% | 87.7% | 92.4% | 84.1% |
| sentinel-1 | S1A | (60, 90] | 6 | 84.3% | 95.7% | 83.2% | 94.5% | 82.0% |
| sentinel-1 | S1A | (90, 120] | 2 | 81.8% | 95.4% | 80.5% | 94.0% | 79.8% |
| sentinel-1 | S1C | (0, 30] | 33 | 88.7% | 80.0% | 87.9% | 79.3% | 53.0% |
| sentinel-1 | S1C | (30, 60] | 28 | 79.1% | 70.7% | 76.5% | 68.4% | 18.0% |
| sentinel-1 | S1C | (60, 90] | 25 | 66.1% | 57.6% | 61.6% | 53.6% | 17.4% |
| sentinel-1 | S1C | (90, 120] | 22 | 52.9% | 43.9% | 45.2% | 37.5% | 17.4% |
| sentinel-1 | S1D | (0, 30] | 24 | 92.0% | 81.1% | 91.4% | 80.6% | 79.3% |
| sentinel-1 | S1D | (30, 60] | 20 | 85.2% | 78.6% | 83.9% | 77.3% | 50.6% |
| sentinel-1 | S1D | (60, 90] | 17 | 81.2% | 76.0% | 79.5% | 74.4% | 50.4% |
| sentinel-1 | S1D | (90, 120] | 13 | 77.6% | 71.2% | 75.4% | 69.2% | 50.5% |
| sentinel-2 | S2A | (0, 30] | 45 | 87.3% | 76.7% | 87.3% | 76.7% | 31.1% |
| sentinel-2 | S2A | (30, 60] | 42 | 78.6% | 68.2% | 78.6% | 68.2% | 10.2% |
| sentinel-2 | S2A | (60, 90] | 41 | 71.0% | 61.5% | 71.0% | 61.5% | 25.6% |
| sentinel-2 | S2A | (90, 120] | 38 | 63.5% | 54.1% | 63.5% | 54.1% | 28.7% |
| sentinel-2 | S2B | (0, 30] | 43 | 93.9% | 94.4% | 93.9% | 94.4% | 88.5% |
| sentinel-2 | S2B | (30, 60] | 41 | 89.9% | 90.6% | 89.9% | 90.6% | 78.4% |
| sentinel-2 | S2B | (60, 90] | 39 | 86.5% | 87.2% | 86.5% | 87.2% | 71.0% |
| sentinel-2 | S2B | (90, 120] | 36 | 83.4% | 84.3% | 83.4% | 84.3% | 68.1% |
| sentinel-2 | S2C | (0, 30] | 47 | 95.5% | 94.4% | 95.5% | 94.4% | 89.8% |
| sentinel-2 | S2C | (30, 60] | 45 | 91.9% | 91.5% | 91.9% | 91.5% | 78.9% |
| sentinel-2 | S2C | (60, 90] | 43 | 88.4% | 89.4% | 88.4% | 89.4% | 70.7% |
| sentinel-2 | S2C | (90, 120] | 40 | 85.9% | 87.3% | 85.9% | 87.3% | 67.0% |

## MODIS, VIIRS, Sentinel-3: the same granule or frame whole repeats later

MODIS/VIIRS: granules start on a fixed UTC grid, so the same start 16 k days later images the same ground if the orbit repeats; the footprint's shift, along track as seconds and across track in km. Sentinel-3: the same frame (relative orbit, seconds after the node) 27 k days later; its sensing start's error.

| platform | lead (d) | n | along track, median abs (s) | p90 (s) | across track, median (km) | p90 (km) |
|---|---|---|---|---|---|---|
| Terra | (0, 30] | 253 | 707.7 | 760.6 | 427.7 | 685.0 |
| Terra | (30, 60] | 473 | 889.7 | 940.2 | 224.3 | 552.8 |
| Terra | (60, 120] | 814 | 605.9 | 928.9 | 370.3 | 663.9 |
| Terra | (120, 240] | 1100 | 646.7 | 929.3 | 310.5 | 789.2 |
| Terra | (240, 400] | 396 | 688.8 | 929.3 | 467.1 | 1042.1 |
| Aqua | (0, 30] | 253 | 892.3 | 941.5 | 237.1 | 598.2 |
| Aqua | (30, 60] | 473 | 549.9 | 866.3 | 439.9 | 713.8 |
| Aqua | (60, 120] | 814 | 726.9 | 932.0 | 301.9 | 766.2 |
| Aqua | (120, 240] | 1100 | 664.6 | 922.6 | 507.1 | 1035.5 |
| Aqua | (240, 400] | 396 | 685.5 | 925.2 | 835.6 | 1468.3 |
| N20 | (0, 30] | 207 | 19.5 | 32.9 | 3.1 | 6.3 |
| N20 | (30, 60] | 387 | 45.3 | 83.8 | 7.6 | 15.9 |
| N20 | (60, 120] | 666 | 99.3 | 174.5 | 17.4 | 32.7 |
| N20 | (120, 240] | 900 | 234.0 | 297.5 | 37.8 | 83.0 |
| N20 | (240, 400] | 324 | 350.9 | 395.3 | 73.1 | 152.8 |
| N21 | (0, 30] | 207 | 7.5 | 16.3 | 2.5 | 7.5 |
| N21 | (30, 60] | 387 | 15.8 | 36.6 | 5.3 | 15.9 |
| N21 | (60, 120] | 666 | 23.5 | 53.2 | 10.6 | 26.2 |
| N21 | (120, 240] | 900 | 30.9 | 49.8 | 9.4 | 28.4 |
| N21 | (240, 400] | 324 | 33.3 | 59.1 | 5.5 | 19.2 |
| S3A | (0, 30] | 260 | 1.0 | 3.0 | nan | nan |
| S3A | (30, 60] | 240 | 1.5 | 4.0 | nan | nan |
| S3A | (60, 120] | 420 | 2.0 | 7.0 | nan | nan |
| S3A | (120, 240] | 600 | 3.0 | 11.0 | nan | nan |
| S3A | (240, 400] | 300 | 6.0 | 10.0 | nan | nan |
| S3B | (0, 30] | 245 | 1.0 | 4.0 | nan | nan |
| S3B | (30, 60] | 224 | 2.0 | 4.0 | nan | nan |
| S3B | (60, 120] | 388 | 3.0 | 7.0 | nan | nan |
| S3B | (120, 240] | 568 | 5.0 | 7.0 | nan | nan |
| S3B | (240, 400] | 292 | 3.0 | 6.0 | nan | nan |

## Landsat 8/9: USGS calendar and timing vs acquired Level-1 scenes

1789 scenes on 40 daytime path/rows, 2025-12-03 01:51:09.242498+00:00 to 2026-12-02 11:16:28.843050+00:00.

- acquired on a calendar date: 100.0% (within 1 day: 100.0%)
- calendar days on which the scene was acquired: 97.8% {'L8': 0.9672, 'L9': 0.988}

| repeat shift, cycles | days | n | median abs (s) | p90 abs (s) | p99 abs (s) |
|---|---|---|---|---|---|
| (0, 1] | 16-16 | 1703 | 5.5 | 11.6 | 19.2 |
| (1, 2] | 32-32 | 1625 | 11.8 | 19.4 | 27.3 |
| (2, 4] | 48-64 | 3010 | 19.7 | 31.4 | 40.9 |
| (4, 8] | 80-128 | 5065 | 33.4 | 52.8 | 61.7 |
| (8, 12] | 144-192 | 3790 | 36.2 | 63.5 | 70.7 |
| (12, 16] | 208-256 | 2528 | 17.9 | 37.3 | 51.6 |
| (16, 23] | 272-368 | 1416 | 11.3 | 19.5 | 26.1 |

| SGP4, days from elements' epoch | n | found | median abs (s) | p90 abs (s) |
|---|---|---|---|---|
| (0, 15] | 52 | 98.1% | 1.7 | 14.2 |
| (15, 30] | 79 | 97.5% | 18.8 | 29.0 |
| (30, 60] | 152 | 97.4% | 48.2 | 70.9 |
| (60, 120] | 295 | 52.5% | 110.9 | 169.3 |
| (120, 240] | 595 | 1.0% | 252.5 | 284.8 |
| (240, 400] | 616 | 0.0% | nan | nan |
