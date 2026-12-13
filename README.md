# Hey there

You can try both of these Python examples without a Telegram account or a COMSOL license

## [AfterVoice](https://github.com/shayan-ssg/AfterVoice)

I built AfterVoice to send two more messages after a Telegram voice note

The fun part was catching a reply that came in five seconds before the first message went out

[The demo](https://github.com/shayan-ssg/AfterVoice/blob/main/demo.py) uses a fake clock so you can replay that timing in a few seconds

## [PiezoBench](https://github.com/shayan-ssg/PiezoBench)

I used Python to compare two sets of material inputs for a piezoelectric ring in COMSOL

Both gave me the same rounded value for d33 but the values for C11 differed by about 27 gigapascals

[The plot](https://github.com/shayan-ssg/PiezoBench/blob/main/stiffness.png) shows what gets lost in the average and [the tests](https://github.com/shayan-ssg/PiezoBench/blob/main/test_piezo.py) check the math against the paper
