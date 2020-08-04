# Welcome to the GnssCal wiki!
## How to use it? It's simple
### Example 1. Cast from DateTime. Use DateTimeExtension.
```cs
using GpsTimeCalc.Extensions;` \\ Before 2.0.0 version of NuGet package<br/>
using GnssCalc.Extensions;` \\ >= 2.0.0 version of NuGet package<br/>
DateTime existedDateTime = new DateTime(2017, 5, 17);` <br/>
GpsDate gpsDate = existedDateTime.ToGpsTime(); \\ It return GpsDate(weeks: 1949, dayOfweek: 3)` <br/>
BdsDate bdsDate = existedDateTime.ToBdsTime(); \\ It return BdsDate(weeks: 593, dayOfweek: 3)` <br/>
YearDoY yearDoY = existedDateTime.ToYearDoY(); \\ It return YearDoY(year: 2017, dayOfyear: 137)` <br/>
```
### Example 2. Cast from gnssTime types. Explicit cast.
```cs
GpsDate gpsDate = new GpsDate(1949, 3);`<br/>
BdsDate bdsDate = (BdsDate)gpsDate; \\ It return BdsDate(weeks: 593, dayOfweek: 3)` <br/>
YearDoY yearDoY = (YearDoY)gpsDate; \\ It return YearDoY(year: 2017, dayOfyear: 137)` <br/>
DateTime dateTime = (DateTime)gpsDate; \\ It return DateTime(2017, 5, 17)` <br/>
```
### Example 2. Cast from gnssTime types. Cast with extension method
```cs
using GpsTimeCalc.Extensions;` \\ Before 2.0.0 version of NuGet package<br/>
using GnssCalc.Extensions;` \\ >= 2.0.0 version of NuGet package<br/>
GpsDate gpsDate = new GpsDate(1949, 3);`<br/>
BdsDate bdsDate = gpsDate.ToBdsDate(); \\ It return BdsDate(weeks: 593, dayOfweek: 3)` <br/>
YearDoY yearDoY = gpsDate.ToYearDoY(); \\ It return YearDoY(year: 2017, dayOfyear: 137)` <br/>
DateTime dateTime = gpsDate.ToDateTime(); \\ It return DateTime(2017, 5, 17)` <br/>
```