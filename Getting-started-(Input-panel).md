# Configuring the settings file:

As mentioned in the README, you should have binary files suitable for your operation system (tested on Windows and Ubuntu) for these 4 programs somewhere on your PC:
1. muscle (or muscle.exe)
1. hmmbuild (or hmmbuild.exe)
1. hmmpress (or hmmpress.exe)
1. hmmscan (or hmmscan.exe)

Then you should give paths to directories containing these files in _settings.ini_ file. Fill in _muscle_dir_ and _hmmer_dir_ options respectively.

Two other important options are paths to profile databases. If they are not set, search for sequence features will be impossible! Fill in _pfam_profiles_ and _cog_profiles_ options.

Also you should set up a _work_dir_.

# Create your first project!
<img src="https://github.com/udavdasha/alnalyser/blob/master/images/wiki/01_input.png" alt="Input panel image">

Paste unaligned sequences in FASTA format into the right panel of the **"Input"** frame and press **"Align now!"** button. If _muscle_ was identified correctly by the script, you will soon see aligned sequences in the left panel. Check the console part to ensure that everything is OK. Here you can enter some parameters for _muscle_: number of iterations (maxiters) and penalties for gap insersion (gapopen) and gap extension (gapextend). **Note that the last two options must be negative values in order to obtain meaningfull result!** They also affect the resulting alignment very much.

Here you can use any sequence names (so long as they remain in FASTA format), but I strongly suggest to use specifically shortened names. You can obtain them with the **"Format converter"** frame. See the corresponding page for more details.

To be fully satisfied, enter project name in **the green entry field** above and press **"Save project"** button. This will create a folder with the corresponding name inside the _work_dir_ you set before. Files for this project will also have this name as a prefix.