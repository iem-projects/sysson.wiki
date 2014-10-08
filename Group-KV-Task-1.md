Participants:
- Kathi
- Paul
- Riccardo
- Lukas
- Thomas
- Shelly

Data file(s): 

Temperature:

We use near surface temperature data in monthly means (one value/ month) over 156 years in the past (1850 - 2005) and 295 years in the future (2006 - 2300). The first two files include 73 latitudes, and 144 longitudes, and the second two(zonal data) with only 18 latitudes.

- 25_tas_Amon_MPI-ESM-LR_historical_r1i1p1_185001-200512.nc
- 25_tas_Amon_MPI-ESM-LR_rcp45_r1i1p1_200601-230012.nc
- ZON_tas_Amon_MPI-ESM-LR_historical_r1i1p1_185001-200512.nc
- ZON_tas_Amon_MPI-ESM-LR_rcp45_r1i1p1_200601-230012.nc

Precipitation:

We use precipitation data in monthly means (one value/ month) over 156 years in the past (1850 - 2005) and 295 years in the future (2006 - 2300). The first two files include 73 latitudes, and 144 longitudes, and the second two(zonal data) with only 18 latitudes.

- 25_pr_Amon_MPI-ESM-LR_historical_r1i1p1_185001-200512.nc
- 25_pr_Amon_MPI-ESM-LR_rcp45_r1i1p1_200601-230012.nc
- ZON_pr_Amon_MPI-ESM-LR_historical_r1i1p1_185001-200512.nc
- ZON_pr_Amon_MPI-ESM-LR_rcp45_r1i1p1_200601-230012.nc

Task:

scanning temperature data and precipitation data and listen to both simultaneously to find different patterns in various geographical regions 

- make decisions on how to read through data dimensions (time[monthly means, anomalies, ...], latitude, longitude/zonal mean) 
- chose specific regions or global data
- find metaphoric sonification designs to distinguish between temperature and precipitation
- compare the zonal data sets to full data sets
 
Brainstorming:
- interesting could be convection areas, e.g., Monsoon areas, where temperature and precipitation are highly interacting; for the delay it is hard in monthly data
- Himalayan region could be interesting on a monthly scale; e.g., compared to UK (where it ia alsways raining)

-(looking at the pr and tas plots to find an interesting region)

-(strange plot - pr is given in kg per square meter per seconds; very small values, very dark; lines of long and lat not able to see)

-(difficult to find same spot in both data sets)

- region: 80 - 95 deg (103-109) E; 20 deg - 30 deg N (44-48)

-(hit enter after changing the uservalues in the gui; then stop and restart again... not very userfriendly ;) pls type the values in!!!)

- 1st attempt - play himalaya panned long; latitude as freq; density is rain

- perhaps larger in long and narower in lat?

- (two sonifications playing the same slice - need to move sliders twice by hand...)

-(playing two sonifications along the same time is not possible)

-(copy and paste didnt work on shellys computer)

- temperature seems to be super stable in  Northern India - cannt be?!!

- new region, where there is more variation in temperature AND in precipitation: boulder, colorado, around 40 n (29), 105 w (52)

- other regions would be better, where on a coarse grid... in order to calibrate the sonification: Darwin (12 s (10-15), 130 east)

Description of Sonification approach:

Audio files:

Sonification Patches:

Discussion and Conclusion:

- might be a coarse resolution, therefore the sound didnt expect our expectations...
- strangly, in darwin again the temperature difference is so small

```scala
// graph function source code

val v = Var("rain")
val tas = Var("temp")

val t = Dim(v, "time")
val p = Dim(v, "pan")
val f = Dim(v, "freq")

val tas_t = Dim(tas, "time")
val tas_p = Dim(tas, "pan")
val tas_f = Dim(tas, "freq")

val speed = UserValue("speed", 1).kr

val tt = t.play(speed)

val x = v.play(tt)
val fr = f.values
val pa = p.values

val y = tas.play(tt)
val fr_2 = tas_f.values
val pa_2 = tas_p.values

val den = x.linlin(0, 6*10.pow(-4), 0, 1000)
val freq = fr.linlin(20, 30, 5000, 5000)
val pos = pa.linlin(Reduce.min(pa), Reduce.max(pa), -1, 1)

val freq_2 = y.linexp(Reduce.min(y).poll(0), Reduce.max(y).poll(0), 300, 2000)
val pos_2 = pa_2.linlin(Reduce.min(pa_2), Reduce.max(pa_2), -1, 1)

//val freq = UserValue("freq", 1000).kr
val amp = UserValue("amp", 0.1).kr
// val density = UserValue("dens", 100).kr

val sig = Resonz.ar(Dust.ar(den), freq, amp)
val pan = Pan2.ar(sig, pos)

val sigs = SinOsc.ar(freq_2, amp) * 0.05
val pans = Pan2.ar(sigs, pos_2)
//val pan_2 = Pan2.ar(sig_2, pos_2)


val mix = Mix(pan + pans)

output := mix  
```