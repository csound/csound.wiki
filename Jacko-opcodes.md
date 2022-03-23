## How to make them work...

1. The set of Jacko-opcodes have to be downloaded, built and installed first according to the description at github (see also manual) inside the plugins-folder.
2. Make sure that for the rt-audio module "null" is chosen, not jack. This can be done either in the rt-configuration window of a GUI or by setting the command line flag -+rtaudio=null. If Jack is chosen instead like for the Jack-connection kit, this will result in an error for the use with Jacko-opcodes.
3. Choosse b- as a multiple of 2 but smaller than -B. -b = 256 and -B = 1024 for example do work well.
3. Choose ksmps equal or larger than the frames/period size of Jack. So e.g frames of Jack are 512, ksmps of the .csd should be also 512. Jack can be conveniently configured by using a GUI like Qjackctl or Cadence.
4. One note on the naming of the ports. The output-channels of Csound may be named by desire. So output1 and output2 is as possible as outL or outR.
5. Note that the connections have to be set in the header section first. The syntax for that is "NnameOfDevice:NameOfPort". On the side of Csound, it is not necessary to state the device, as csound6 is the default. So in practice this translates to something like this:

   JackoAudioInConnect 	"source:out.1", "input1"

   and

   JackoAudioOutConnect	"output1",  "target:in.1"
