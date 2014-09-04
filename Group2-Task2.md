Participants: Robert, Martin, Holger, Kathi

Brainstorming:

El nino
region: -170 - 120 grad, aequator: +/- 5; vertikal nur 5 werte: quasi eindimensionale daten

- (automatisch datenset behalten, wenn im sonifikationspatch etwas geaendert wird...)

- adaption des gestrigen sonif-patches von HH auf die tas daten; es gibt schon einen tick (click) fuer monats und jahrangabe

- andere region, die von el nino auch beeinflusst ist, glz. abspielen (unterstreucht viell. wahrnehmung des phaenomens)

- testen versch. freq mappings; min und max werte per hand geraten (ausrechenn mit Reduce funktion geht leider nicht wenn die matrix zu groß ist)

- lon zufaellig gewaehlt und gepannt, lat geht durch die 5 werte
versuch: alles zufaellig zu machen, hohe density, 

- (java: tzahlenformat deutsch (komma statt punkt!))

- slowing down playing extremly to understand/ control sonification design

- entweder granular synthese mit zufaelligen sehr dichten sounds oder mehrkanal sound glz. um lat 

- desnity: 820 mal wird zufaellig ein wert gewaehlt, aber grain laenge laenger machen - "weichzeichner" um große konturen besser zu hoeren

- martin zeigt aus dem internet plots zu el nino und el nina ueber den ganzen globus und versch. variablen

- freq getuned

- polyrhythmik kommt  raus, wenn 2 jahre pro sekunden

- regen daten dazugenommen - als regensounds darueber

- (wenn fenster zu groß wird (zb zuviele user values) verschwinden die controls unten)

- regen mit linlin gemappt weil temperatur anders funktioniert als temperatur (weil regen absoluten nullpunkt hat);  wir wollen nichts hoeren wenns nicht regnet; im monatsmttel regnet es immer; frequenzen so weit aufgespreizt, dass die extremen regenevents deutlich rauskommen, sonst grummeln

- discussion: concentration on el nino with more rain (little rain - less than average -  is in the mapping more or less ignored)

- (envelope als buffer ist schwierig zu implementieren)

- temperatur folgt normalverteilung; regen eher einem exponentiellen abfall - wieder an max value per hand gedreht

- tas und pr glz: bei schnellem abspielen ist es schwierig, die gleichzeitigkeit zu hoeren, weil die regen-grains länger sind als die temperatur-grains

- change mapping polarity of pr sound: pr as very high values; versuch wieder eingestellt; man muesste das per hand gewahlte maximum (aus der pr verteilung) besser einstellen/ mit mehr info als daumen mal pi....



Participants:

Data file(s): 
Eastward wind
- ZON_50hPa_ua_Amon_MPI-ESM-LR_historical_r1i1p1_185001-200512.nc
- ZON_50hPa_ua_Amon_MPI-ESM-LR_rcp45_r1i1p1_200601-230012.nc
- ZON_200hPa_ua_Amon_MPI-ESM-LR_historical_r1i1p1_185001-200512.nc
- ZON_200hPa_ua_Amon_MPI-ESM-LR_rcp45_r1i1p1_200601-230012.nc 

Northward wind
- ZON_50hPa_va_Amon_MPI-ESM-LR_historical_r1i1p1_185001-200512.nc
- ZON_50hPa_va_Amon_MPI-ESM-LR_rcp45_r1i1p1_200601-230012.nc
- ZON_200hPa_va_Amon_MPI-ESM-LR_historical_r1i1p1_185001-200512.nc
- ZON_200hPa_va_Amon_MPI-ESM-LR_rcp45_r1i1p1_200601-230012.nc 


Task:

Compare wind patterns in upper and lower atmosphere.

- Make decision on how to read through data dimensions (time, latitudes)
- Chose specific regions or use global data
- Combine Eastward and Northward wind 
- Represent the spatial characteristic of the data by your sonification 
 
Description of Sonification approach:

Audio files:

Sonification Patches:

Discussion and Conclusion:

// graph function source code

val tas = Var("tas")
val dTim = Dim(tas, "time")
val density = UserValue("density", 20).kr


val dLat = Dim(tas, "lat")
val dLon = Dim(tas, "lon")

val pr = Var("pr")
val dTimP = Dim(pr, "time")
val dLatP = Dim(pr, "lat")
val dLonP = Dim(pr, "lon")

val freq = UserValue("speed", 1).kr

val mClick = UserValue("Month click volume", 1).kr
val yClick = UserValue("Year click volume", 1).kr

val envBuf = Buffer("env")


// unroll time
val dp = dTim.play(freq)
val dpP = dTimP.play(freq)


// scaling
//val minTas = 198
//val maxTas = 315.4
val minTas = 280
val maxTas = 305
val tasp = tas.play(dp)

val minPr = 0
val maxPr = 0.5E-4
val prp = pr.play(dpP)

// get num of latitudes
val dLatV = dLat.values
val nLat = (Reduce.max(dLatV) - Reduce.min(dLatV)) / 2.5

val dLonV = dLon.values
val nLon = (Reduce.max(dLonV) - Reduce.min(dLonV)) / 2.5

val nPoints = nLon * nLat

nLat.poll(0, "nLat")
nLon.poll(0, "nLon")
// scan fn
//val scan = LFSaw.ar(freq).linlin(-1,1,0,1)


// sample
val trig = Dust.ar(density)
val trig2 = Dust.ar(density/3)
//val trig = Dust.ar(nPoints * freq)

// scan through north-east point
//val lat = scan * nLat //TRand.ar(0, maxLat, trig)

// take random point east-west
val lat = TIRand.ar(0, nLat, trig)
val lon = TIRand.ar(0, nLon, trig)
val dim = lon + (lat * nLon)
//val dim = TIRand.ar(0, nPoints)
val tasv = Select.ar(dim, tasp).linexp(minTas, maxTas, 200, 2000)

val prv = Select.ar(dim, prp)
val prf = Clip.ar(prv.linexp(minPr, maxPr, 100, 300), 100, 300)

//(lon + (lat * maxLon)).poll(20)

tasv.poll(1, "Freq:")

val grainLen = 0.025
// chan, trig, dur, freq, pan
val tasSnd = GrainSin.ar(2, trig, 0.15, tasv,
         lon.linlin(0, nLon, -1,1), maxGrains = 2048) * 0.03



val prSnd =  (GrainSin.ar(2, trig2, (prv.linlin(minPr, maxPr, 0.001,
0.3)), prf,
         lon.linlin(0, nLon, -1,1), envBuf = envBuf, maxGrains = 2048)
* 0.05)


//val pano = DelayN.ar(Pan2.ar(RHPF.ar(trig, tasv, 0.1) * 0.1,
lon.linlin(0, nLon, -1,1)), grainLen * 0.15 )
val pano = DC.ar(0)
val rev = GVerb.ar((tasSnd + prSnd + pano) * 0.01)          

output := tasSnd + prSnd + pano + rev + ((RHPF.ar(Impulse.ar(freq) *
mClick, 2000, 0.1) + RHPF.ar(Impulse.ar(freq/12) * yClick, 2000, 0.1)) *
0.3)
