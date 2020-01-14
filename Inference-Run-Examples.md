# Examples
 
The supplied examples can be used directly to quickly bootstrap a demo. There are two executables:

- simple_wav2letter_example can by used to quickly transcribe a single audio file.
- multithreaded_wav2letter_example can by used to quickly transcribe many audio files.
 

Download the example module from AWS S3
 
```Shell Session
~$> mkdir model
for f in acoustic_model.bin arch.txt decoder_options.json feature_extractor.bin language_model.bin lexicon.txt tokens.txt ; do wget http://dl.fbaipublicfiles.com/wav2letter/inference/examples/model/${f} ; done

~/model$>ls -sh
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
~$> mkdir audio
~$> cd audio
~/audio$>  wget -qO- http://www.openslr.org/resources/12/dev-clean.tar.gz | tar xvz
~/audio$> find LibriSpeech/dev-clean -type f -name "*.flac" -exec echo sox {} {}".wav"  \;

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
 
 
 
```Shell Session# Examples
 
The supplied examples can be used directly to quickly bootstrap a demo. There are two executables:

- simple_wav2letter_example can by used to quickly transcribe a single audio file.
- multithreaded_wav2letter_example can by used to quickly transcribe many audio files.
 

Download the example module from AWS S3
 
```Shell Session
~$> mkdir model
~$> cd model
~/model$> for f in acoustic_model.bin arch.txt decoder_options.json feature_extractor.bin language_model.bin lexicon.txt tokens.txt ; do wget http://dl.fbaipublicfiles.com/wav2letter/inference/examples/model/${f} ; done

~$model>ls -sh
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
~$> wget -qO- http://www.openslr.org/resources/12/dev-clean.tar.gz | tar xvz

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
~/wav2letter/build:> cmake .. -DCMAKE_INSTALL_PREFIX=$HOME/usr  -DCMAKE_BUILD_TYPE=RelWithDebInfo -DW2L_BUILD_LIBRARIES_ONLY=ON -DW2L_BUILD_INFERENCE=ON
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
  --output_files_base_path=~/audio/output --input_files_base_path=$HOME/model
Started features model file loading ...
Completed features model file loading elapsed time=35445microseconds

Started acoustic model file loading ...
Completed acoustic model file loading elapsed time=1212milliseconds

Started tokens file loading ...
Completed tokens file loading elapsed time=555microseconds

Tokens loaded - 9998 tokens
Started decoder options file loading ...
Completed decoder options file loading elapsed time=30microseconds

Started create decoder ...
[Letters] 9998 tokens loaded.
[Words] 200001 words loaded.
Completed create decoder elapsed time=688milliseconds

Started converting audio input from stdin to text... ...
Creating LexiconDecoder instance.
#start (msec), end(msec), transcription
1000,2000,
2000,3000,it might
3000,4000,just as well be
4000,5000,some one else's
5000,6000,wedding
6000,7000,so unimportant
7000,8000,is the part which i am
7471.06,7942.12,set to play in it
Completed converting audio input from stdin to text... elapsed time=1286milliseconds
```
 
multithreaded_wav2letter_example translates any number of audio files to equivalent text:

~:> git clone https://github.com/facebookresearch/wav2letter.git
~/> cd wav2letter
~/wav2letter:> mkdir build
~/wav2letter/build:> cd build
~/wav2letter/build:> cmake .. -DCMAKE_INSTALL_PREFIX=$HOME/usr  -DCMAKE_BUILD_TYPE=RelWithDebInfo -DW2L_BUILD_LIBRARIES_ONLY=ON -DW2L_BUILD_INFERENCE=ON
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
  --output_files_base_path=~/audio/output --input_files_base_path=$HOME/model
Started features model file loading ...
Completed features model file loading elapsed time=35445microseconds

Started acoustic model file loading ...
Completed acoustic model file loading elapsed time=1212milliseconds

Started tokens file loading ...
Completed tokens file loading elapsed time=555microseconds

Tokens loaded - 9998 tokens
Started decoder options file loading ...
Completed decoder options file loading elapsed time=30microseconds

Started create decoder ...
[Letters] 9998 tokens loaded.
[Words] 200001 words loaded.
Completed create decoder elapsed time=688milliseconds

Started converting audio input from stdin to text... ...
Creating LexiconDecoder instance.
#start (msec), end(msec), transcription
1000,2000,
2000,3000,it might
3000,4000,just as well be
4000,5000,some one else's
5000,6000,wedding
6000,7000,so unimportant
7000,8000,is the part which i am
7471.06,7942.12,set to play in it
Completed converting audio input from stdin to text... elapsed time=1286milliseconds
```
 
multithreaded_wav2letter_example translates any number of audio files to equivalent text:
