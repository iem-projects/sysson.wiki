# 'Pitch Layers' Sonification

Template of the [[Release Workshop|ReleaseWorkshop]].

## Description

## Data Sets

[test.zip](data/test.zip)

## Patch

```scala
// Version: 25-Nov-15_2

// allow to use this both for
// matrix data and single scalar input
// (for testing)
val MATRIX = true

case class Par(vp: GE, ok: GE)

val v       = Var("var")
val dimLay  = Dim(v, "layer")
val dimTime = Dim(v, "time" )
val dimPan  = Dim(v, "pan"  )

val tempo           = UserValue("speed [1/s]", 1).kr
val sideThresh      = UserValue("threshold in var", 0.0).kr
val maxValue        = UserValue("max in var", 4.0).kr
val pitchRange      = UserValue("pitch-range [semi-tones]", 12).kr
val valuesPerTick   = UserValue("values per tick", 12).kr
val tickAmp         = UserValue("tick amplitude [0...1]", 0.1).kr

val timeP   = dimTime.play(tempo)
val vp0     = v.play(timeP, maxNumChannels = 100, interp = 2)
val ok      = CheckBadValues.ar(vp0, post = 0) sig_== 0
val vp      = Gate.ar(vp0, ok)

Elapsed := timeP

val layVals   = dimLay.values
val layAxis   = vp0.axis(dimLay).values

// val latVals  = vp.axis(dimLat ).values

val tick    = (timeP % valuesPerTick) sig_== 0

val anom    = vp  // data is assumed to be anomaly already

// pressure level range:
// 100 hPa ... 10 hPa
// where 10 hPa highest pitch
//      100 hPa lowest  pitch
// values are roughly logarithmically spaced

val side        = anom < sideThresh  // too low = 1, too high = 0
val octave      = side * 2

val layerLo     = Reduce.min(layVals)
val layerHi     = Reduce.max(layVals)
val pitchClass  = layAxis.max(1.0e-7).explin(layerLo, layerHi, pitchRange, 0)
  .roundTo(1)

val pitch       = octave * 12 + 60 + pitchClass

// --- debug printing ---
val PRINT = false

if (PRINT) {
  val trig = Impulse.ar(tempo)  // time-synchronous trigger
  anom .poll(trig, "anom")
  pitch.poll(trig, "pch ")
}

val freq        = pitch.clip(12, 135).midicps
val ampCorr     = AmpCompA.ar(freq)
val amp         = (anom / maxValue).abs.min(1.0) * ampCorr

val gain        = -6.0.dbamp / NumChannels(vp).sqrt

val osc         = SinOsc.ar(freq) * amp
val fill        = WhiteNoise.ar(0.1)
val sig         = (Mix(osc) * ok + fill * (1 - ok)) * gain

val tickTrig    = Trig1.ar(tick, dur = SampleDur.ir)
val tickSig     = Decay.ar(tickTrig, 0.1).min(1) * WhiteNoise.ar(tickAmp)

val outSig      = sig + tickSig

output := Pan2.ar(outSig)  // TODO: decide panorama / stereo image
```