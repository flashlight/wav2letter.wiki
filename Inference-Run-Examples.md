# Examples
 
The supplied examples can be used directly to quickly bootstrap a demo. There are two executables:

- simple_wav2letter_example can by used to quickly transcribe a single audio file.
- multithreaded_wav2letter_example can by used to quickly transcribe many audio files.
 

Download the example module from AWS S3
 
```Shell Session
~$>ls -sh ~/model/
total 270M
254M acoustic_model.bin  
1.0K arch.txt	 
512 decoder_options.json   
512 feature_extractor.bin   
13M language_model.bin	
4.0M lexicon.txt   
82K tokens.txt
```
Download audio samples from

```Shell Session
~$> wget -qO- http://www.openslr.org/resources/12/train-clean-100.tar.gz | tar xvz
~$> wget -qO- http://www.openslr.org/resources/12/dev-clean.tar.gz | tar xvz
~$> wget -qO- http://www.openslr.org/resources/12/test-clean.tar.gz | tar 
```

avidov@devfair0325:~/wav2letter/build$
 
~:> ls audio
sample0001.wav  sample0002.wav  sample0003.wav
 
~:> file audio/*
audio/sample0001.wav: RIFF (little-endian) data, WAVE audio, Microsoft PCM, 16 bit, mono 16000 Hz
audio/sample0002.wav: RIFF (little-endian) data, WAVE audio, Microsoft PCM, 16 bit, mono 16000 Hz
audio/sample0003.wav: RIFF (little-endian) data, WAVE audio, Microsoft PCM, 16 bit, mono 16000 Hz
```
 
Ideal audio file length is 15sec and format 16khz .WAV file.
Say wew have our audio samples at ~/audio.
 
```Shell Session
~:> ls audio
sample0001.wav  sample0002.wav  sample0003.wav
 
~:> file audio/*
audio/sample0001.wav: RIFF (little-endian) data, WAVE audio, Microsoft PCM, 16 bit, mono 16000 Hz
audio/sample0002.wav: RIFF (little-endian) data, WAVE audio, Microsoft PCM, 16 bit, mono 16000 Hz
audio/sample0003.wav: RIFF (little-endian) data, WAVE audio, Microsoft PCM, 16 bit, mono 16000 Hz
```
 
 
 
```Shell Session
~:> git clone https://github.com/facebookresearch/wav2letter.git
~/> cd wav2letter
~/wav2letter:> mkdir build
~/wav2letter/build:> cd build
~/wav2letter/build:> cmake .. -DCMAKE_INSTALL_PREFIX=$HOME/usr  -DCMAKE_BUILD_TYPE=RelWithDebInfo -DW2L_BUILD_LIBRARIES_ONLY=ON -DW2L_BUILD_INFERENCE=ON DW2L_INFERENCE_BACKEND=fbgemm 
~/wav2letter/build:> cmake W2L_BUILD_LIBRARIES_ONLY.
~/wav2letter/build:> make -j$(nproc)
...

 
The examples come packed with a serilized Mel feature extraction model.
```Shell Session
wget https://dl.fbaipublicfiles.com/wav2letter/inference/examples/model/

ls -sh ~/model/
total 270M
254M acoustic_model.bin  1.0K arch.txt	 512 decoder_options.json   512 feature_extractor.bin   13M language_model.bin	4.0M lexicon.txt   82K tokens.txt
avidov@devfair0325:~/wav2letter/build$
```
 
 
 
```Shell Session
~/wav2letter/build:> ../src/inference/examples/multithreaded_wav2letter_example \
  --input_audio_file_of_paths=~/input_files_paths.txt
  --output_files_base_path=~/audio/output --lexicon_file=~/lexicon.txt
```
 
```
$>cat audio.wav | simple_wav2letter_example --input_audio_file="" --lexicon_file=/home/avidov/lexicon.txt
 
Started features model file loading ...
Completed features model file loading elapsed time=25737microseconds
 
Started acoustic model file loading ...
Completed acoustic model file loading elapsed time=2783milliseconds
 
Started tokens file loading ...
Completed tokens file loading elapsed time=4650microseconds
 
Tokens loaded - 9998 tokens
Started create decoder ...
[Letters] 9998 tokens loaded.
[Words] 200001 words loaded.
Completed create decoder elapsed time=19625milliseconds
 
Started converting audio input from stdin to text... ...
Creating LexiconDecoder instance.
#start (msec), end(msec), transcription
1000,2000,
2000,3000,uncle julia said
3000,4000,and auntie
4000,5000,helen can't to finish
5000,6000,my toilet
6000,7000,while they were making theirs
7000,8000,
8000,9000,there now
9000,10000,you have nothing to complain
10000,11000,of in the way of
11000,12000,looks she remarked at
11601.1,12202.1,the completion
11601.1,11601.1,of the ceremony
Completed converting audio input from stdin to text... elapsed time=2395milliseconds
```
 
multithreaded_wav2letter_example translates any number of audio files to equivalent text:
