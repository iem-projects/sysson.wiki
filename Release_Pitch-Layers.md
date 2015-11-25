# 'Pitch Layers' Sonification

Template of the [[Release Workshop|ReleaseWorkshop]].

## Description

This sonification targets anomaly data with at least two dimensions:

- the `time`  dimension is used to unroll the data in time during playback
- the `layer` dimension is used to assign pitches to the data

For three dimensional data, the variant `-pan` may be used. This allows to assign the 
third dimension to a stereo panorama position. The input data will be automatically
spread from left (minimum in the pan-dimension) to right (maximum in the pan-dimension).

To better understand the sound model, the variant `-calib` is provided. Instead of
a matrix input, a user value number box is provided to enter the data value, a
virtual layer position and the minimum and maximum layer values across which the
pitch range is spread.

- Values per tick: For example with a time resolution of 1 sample per month,
  a value of `12` gives tick markers every year. If the time resolution is 1 sample per day,
  a value of [`365.2422`](http://pumas.jpl.nasa.gov/examples/index.php?id=46) gives year markers.

## Data Sets

The sonification has been developed using this data-set:

- `RO-MultiSatelliteClimatologies-SEremoved_plevData_months_012002-122010_anomalies.nc`

We use the `temp_anom` variable for temperature anomalies which demonstrates
the quasi-biannual-oscillation (QBO) phenomenon. This occurs in the `plev` range
from 10 hPa to 100 hPa around equatorial latitudes (e.g. +- 5 degrees north/south).
One would thus normally index the latitude dimension and slice the pressure-levels
dimensions accordingly.

It is also possible to use other anomaly data.

## Downloads

[QBO_Tests.mllt.zip](data/QBO_Tests.mllt.zip)

## Patch

```scala
// Version: 25-Nov-15_5

// if `false`, exchange matrix data for single scalar input
val MATRIX  = true

// if `true`, request a dimension for panorama
val PAN     = true

case class Par(vp: GE, ok: GE, timeP: GE, layAxis: GE, 
               layLo: GE, layHi: GE, panPos: GE)

lazy val tempo          = UserValue("Speed [1/s]", 1).kr
lazy val sideThresh     = UserValue("Threshold in var", 0.0).kr
lazy val maxValue       = UserValue("Max in var", 4.0).kr
lazy val pitchRange     = UserValue("Pitch-range [semi-tones]", 12).kr
lazy val layMode        = UserValue("Layer mode [0=lin,1=exp]", 1).kr
lazy val valuesPerTick  = UserValue("Values per tick", 12).kr
lazy val tickAmp        = UserValue("Tick amplitude [0...1]", 0.1).kr

// force lazy
def userValues() = Seq(tempo, sideThresh, maxValue, pitchRange,
                       layMode, valuesPerTick, tickAmp)

lazy val trig = Impulse.ar(tempo)  // time-synchronous trigger

val par: Par = if (MATRIX) {
  userValues()
  
  val v       = Var("var")
  val dimLay  = Dim(v, "layer")
  val dimTime = Dim(v, "time" )
    
  val timeP   = dimTime.play(tempo)
  val vp0     = v.play(timeP, maxNumChannels = 100, interp = 2)
  val ok      = CheckBadValues.ar(vp0, post = 0) sig_== 0
  val vp      = Gate.ar(vp0, ok)
  
  Elapsed := timeP
  
  val layVals   = dimLay.values
  val layAxis   = vp0.axis(dimLay).values
  
  val layLo     = Reduce.min(layVals)
  val layHi     = Reduce.max(layVals)

  val panPos:GE = if (!PAN) 0.0 else {
    val dimPan  = Dim(v, "pan")
    val panVals = dimPan.values
    val panLo   = Reduce.min(panVals)
    val panHi   = Reduce.max(panVals)
    val panAxis = vp0.axis(dimPan).values
    val hasPan  = (panHi - panLo).signum
    val panScale= panAxis.linlin(panLo, panHi, -1, 1)
    // if !hasPan, scale is NaN!
    Select.ar(hasPan, Seq[GE](0.0, panScale))
  }
  
  Par(vp = vp, ok = ok, timeP = timeP, layAxis = layAxis, 
      layLo = layLo, layHi = layHi, panPos = panPos)

} else {
  val vp      = K2A.ar(UserValue("var"       ,     0.0).kr)
  val layAxis0= K2A.ar(UserValue("layer"     ,  5000.0).kr)
  val layLo   = K2A.ar(UserValue("layer-low" ,  1000.0).kr)
  val layHi   = K2A.ar(UserValue("layer-high", 10000.0).kr)
  userValues() // _after_ the manual variable fields
 
  val layAxis = layAxis0.clip(layLo, layHi) 
  val timeP = Stepper.ar(trig = trig, lo = 0, hi = 1000000000, step = 1)
  
  Par(vp = vp, ok = 1, timeP = timeP, layAxis = layAxis, 
      layLo = layLo, layHi = layHi, panPos = 0.0)
}

import par._

// val tick    = (timeP % valuesPerTick) sig_== 0
val tick    = HPZ1.ar(timeP % valuesPerTick) < 0
timeP.poll(1, "time")

val anom    = vp  // data is assumed to be anomaly already

// pressure level range:
// 100 hPa ... 10 hPa
// where 10 hPa highest pitch
//      100 hPa lowest  pitch
// values are roughly logarithmically spaced

val side        = anom > sideThresh  // too low = 0, too high = 1
val octave      = side * 2

val pcExp       = layAxis.explin(layLo, layHi, pitchRange, 0)
val pcLin       = layAxis.linlin(layLo, layHi, pitchRange, 0)
val pcSel       = Select.ar(layMode, Seq(pcLin, pcExp)).roundTo(1)
val pcOk        = CheckBadValues.ar(pcSel, post = 0) sig_== 0
val pitchClass  = Gate.ar(pcSel, pcOk) 

val pitch       = octave * 12 + 60 + pitchClass

// --- debug printing ---
val PRINT = false

if (PRINT) {
  anom .poll(trig, "anom")
  pitch.poll(trig, "pch ")
}

val freq        = pitch.clip(12, 135).midicps
val ampCorr     = AmpCompA.ar(freq)
val amp         = (anom / maxValue).abs.min(1.0) * ampCorr

val gain        = -3.0.dbamp / NumChannels(vp).sqrt

val osc         = Pan2.ar(SinOsc.ar(freq), panPos) * amp
val fill        = WhiteNoise.ar(0.1)
val sig         = (Mix(osc) * ok + fill * (1 - ok)) * gain

val tickTrig    = Trig1.ar(tick, dur = SampleDur.ir)
val tickSig     = Decay.ar(tickTrig, 0.1).min(1) * WhiteNoise.ar(tickAmp)

val outSig      = sig + Pan2.ar(tickSig)

output := outSig
```