Goal
1. How to measure safety and validation of vehicles? Do we compare human vs robot miles?
2. How to define safety or teach a car to be safe? How to reduce incident rates?

Safety considerations
* Behavioral - driving decisions/ behavior
* Functional - system fault/ failure, (back up systems)
* Crash - crash safety
* Operational - vehicle and passengers
* Non-collisions - vehicle to vehicle

Crashes can be broken down into these categories ( This was the most useful)
* Rear end - following too close
* Intersection - turning
* Road departure - stay within lane/ going off road
* Lane change - passing other cars

Category of metrics
* Driving environment ( light, weather, roadway ( curve, straight), day of week, intersection, speed limit
* Driver facts ( alcohol, vision, speed, violations, age)
* Vehicle ( movement prior, driver maneurvor)

Degrees of Freedom for metrics:
* Vehicle
* Other Vehicle
* Environment ( i.e lanes)
* Sensors ( kinematics, positioning, radar) or (position,direction,acceleration,speed)

My sense is ( This is also pretty useful). Double down on what works
* Driving environment ( not car, surroundings)
* Driving behavior ( car and decision making)
* Other car behaviors
* Passenger and car experience

Feel like what is important
* Is really scenario coverage. From this [article](https://medium.com/self-driven/a-decade-after-darpa-our-view-on-the-state-of-the-art-in-self-driving-cars-3e8698e6afe8)
* Inputs ( Dimensions) >>> Scenarios >>> Variation of environment factors
* Scenarios is key here



Articles
* https://arxiv.org/abs/1708.06374
* [waymo](https://static.googleusercontent.com/media/www.google.com/en//selfdrivingcar/files/reports/report-0816.pdf) monthly reports 
* High level report on how waymo thinks about [safety](https://storage.googleapis.com/sdc-prod/v1/safety-report/waymo-safety-report-2017-10.pdf)
* Traffic department relies on GES. This is a system of metrics and procedures to log crash statistics. This contains list of fields/ [metrics](https://crashstats.nhtsa.dot.gov/Api/Public/Publication/812320) that transportation department typically logs
* Traffic department research to correlate events with [pre-crash](https://www.nhtsa.gov/sites/nhtsa.dot.gov/files/pre-crash_scenario_typology-final_pdf_version_5-2-07.pdf) data. See page 21 for useful categorization
* Example python code to find [correlation](https://www.datarobot.com/blog/python-getting-started-with-data-science/) between traffic datasets
* Example of [fault](http://www.electronicdesign.com/automotive/formula-accounts-fault-self-driving-vehicle-accidents) to see if self driving car at fault

“Description of the SHRP 2 Naturalistic Database and the Crash, Near-Crash, and Baseline Data
Sets.” Virginia Tech Transportation Institute (VTTI), April 2016. https://vtechworks.lib.vt.edu/bitstream/
handle/10919/70850/SHRP_2_CrashNearCrashBaselineReport_4-25-16.pdf?sequence=1

* Useful datasets
   * Michigan collected naturalistic [datasets](https://www.its-rde.net/index.php/data/searchdata?ops=2) here
   * Data dictionary located [here](https://www.its-rde.net/index.php/component/jdownloads/send/30/152?option=com_jdownloads) 
   * Michigan [proposal](https://mcity.umich.edu/wp-content/uploads/2017/05/Mcity-White-Paper_Accelerated-AV-Testing.pdf) for evaluating safety