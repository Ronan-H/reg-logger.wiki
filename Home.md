# Reg Logger

## The idea
Many people choose to monitor their homes using CCTV and other smart home related technology.
This project aims to extend this monitoring to the vehicle traffic on the road outside the home. This
project may also have applications for research purposes, ie. To study traffic patterns.

## How it works
A Raspberry PI camera is used to estimate a passing car’s speed. This information is used to
calculate the time to wait before a DSLR camera captures a single high resolution image at the right
moment.
This has been accomplished already. For this to be useful though, the DSLR image should be
processed using OpenALPR, a library for using OCR technology to process images of car licence
plates into text. This text could be added to a MySQL database, along with other details (speed,
direction, timestamp,...).
(The codebase is currently entirely Java, although using Python may prove easier for running
OpenALPR and perhaps other areas)

## Usage ideas
- To detect suspicious vehicles, eg. A car passing by slowly multiple times, after never before
passing the house, may be somebody searching for empty/insecure houses to break into
- Notifications for the user when certain vehicles pass by/stop at the house, eg. The post van
stopping by, bins collected, etc
- May be useful for research projects, eg. Queries like “What percentage of cars are over the speed
limit passing the house?”
- With multiple setups, traffic flow through neighborhoods can be studied (eg. In Renmore, a road
was made one-way because of too many people cutting through a neighborhood to avoid traffic)
