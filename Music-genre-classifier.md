## Music genre classifier

Contains a pre-trained SVM classifier to classify audio into 10 music genres - blues, classical, country, disco, hiphop, jazz, metal, pop, reggae, rock. This classifier was trained using mfcc, gfcc, spectral and chroma features. The baseline dataset used in GTZAN. 

The following commands in Python can be used to classify your data.

```
from pyAudioProcessing.run_classification import classify_ms

# Classify a single file
results = classify_ms(file="/Users/xyz/Documents/audio.wav")

# Classify multiple files with known paths
results = classify_ms(
    file_names={
        "audios_1": ["/Users/xyz/Documents/audio.wav", "/Users/xyz/Desktop/sound.wav"], 
        "audios_2": ["/Users/xyz/Downloads/sound_4.wav"]
    }
)

# Classify multiple files stored in the directory structure as specified in the readme
# folder -> sub-folder/s -> audio files
results = classify_ms(folder_path="/Users/xyz/Documents/audios")