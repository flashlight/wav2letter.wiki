# Examples
 
The supplied examples can be used directly to quickly bootstrap a demo. There are two executables:

- simple_wav2letter_example can by used to quickly transcribe a single audio file.
- multithreaded_wav2letter_example can by used to quickly transcribe many audio files.
 

Download the example trained models from AWS S3
 
```Shell Session
~$> mkdir model
~$> cd model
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

Download LibriSpeech audio samples from openslr.org

```Shell Session
~$> mkdir audio
~$> cd audio
~/audio$>  wget -qO- http://www.openslr.org/resources/12/dev-clean.tar.gz | tar xvz
~/audio$> find LibriSpeech/dev-clean -type f -name "*.flac" -exec echo sox {} {}".wav"  \;
~/audio$ find LibriSpeech/dev-clean -type f -name "*.wav" > LibriSpeech-dev-clean-wav.lst
```
We should have 2703 audio files.

```Shell Session
~/audio$> wc -l LibriSpeech-dev-clean-wav.lst
2703 LibriSpeech-dev-clean-wav.lst
```
## simple_wav2letter_example
simple_wav2letter_example can be used as a unix pipe to dump translation for a wav stream.

```Shell Session
~/wav2letter/build$> make simple_streaming_asr_example
~/wav2letter/build$ cat ~/audio/LibriSpeech/dev-clean/777/126732/777-126732-0077.flac.wav | \
      inference/inference/examples/simple_streaming_asr_example --input_files_base_path ~/model
avidov@devfair0325:~/wav2letter/build$ cat ~/audio/LibriSpeech/dev-clean/777/126732/777-126732-0070.flac.wav | inference/inference/examples/simple_streaming_asr_example --input_files_base_path ~/model
Started features model file loading ...
Completed features model file loading elapsed time=46557 microseconds

Started acoustic model file loading ...
Completed acoustic model file loading elapsed time=2058 milliseconds

Started tokens file loading ...
Completed tokens file loading elapsed time=1318 microseconds

Tokens loaded - 9998 tokens
Started decoder options file loading ...
Completed decoder options file loading elapsed time=388 microseconds

Started create decoder ...
[Letters] 9998 tokens loaded.
[Words] 200001 words loaded.
Completed create decoder elapsed time=884 milliseconds

Started converting audio input from stdin to text... ...
Creating LexiconDecoder instance.
#start (msec), end(msec), transcription
0,1000,
1000,2000,he was out of his
2000,3000,mind with something
3000,4000,he overheard about eating
4000,5000,people's flesh
5000,6000,and drinking blood
6000,7000,what's the good of
7000,7315,of talking like that
Completed converting audio input from stdin to text... elapsed time=1302 milliseconds
```

We can verify the transcription quality by inspecting the audio's file transcription.

```Shell Session
:~/wav2letter/build$ grep 0070 ~/audio/LibriSpeech/dev-clean/777/126732/777-126732.trans.txt
777-126732-0070 HE WAS OUT OF HIS MIND WITH SOMETHING HE OVERHEARD ABOUT EATING PEOPLE'S FLESH AND DRINKING BLOOD WHAT'S THE GOOD OF TALKING LIKE THAT
```

It can also transcribe a single file by directly pointing to it:

```Shell Session
~/wav2letter/build$> make simple_streaming_asr_example
~/wav2letter/build$> inference/inference/examples/simple_streaming_asr_example \
      --input_files_base_path ~/model                                          \
      --input_audio_file ~/audio/LibriSpeech/dev-clean/777/126732/777-126732-0076.flac.wav
...
#start (msec), end(msec), transcription
0,1000,
1000,2000,i wish he
2000,3000,had never been to school
3000,4000,missus
4000,4260,began again brusquely
Completed converting audio input file=/private/home/avidov/audio/LibriSpeech/dev-clean/777/126732/777-126732-0076.flac.wav to text... elapsed time=914 milliseconds
```

## multithreaded_streaming_asr_example

multithreaded_streaming_asr_example can convert a large list of audio files using multiple threads.

```Shell Session
~/wav2letter/build$> make multithreaded_streaming_asr_example
~/wav2letter/build$ inference/inference/examples/multithreaded_streaming_asr_example \ 
         --input_files_base_path ~/model                                             \
         --input_audio_file_of_paths ~/audio/LibriSpeech-dev-clean-wav.lst           \
         --max_num_threads $(nproc)
```
 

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
