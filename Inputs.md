The inputs can be described as 3 main objects:
1. Raw reset data (resets_output.txt)
2. Geant4 Simulation data (g4_output.txt)
3. Input parameters


## resets_output.txt

This is the experimental data (or the data simulated to be the experimental data) and is an output of all pixels over multiple events. The format of resets_output.txt is a DataFrame output from qpixar with columns={'', 'event', 'pixel_x', 'pixel_y', 'reset_time', 'TSLR', 'nMCParticles', 'MC_TrackIDs', 'MC_Weights', 'Unnamed: 0'}.



## g4_output.txt

This is the truth data from the qpixg4 portion of the simulation. This includes deposit information and is in the format of a DataFrame with columns={'', 'event', 'xi', 'xf', 'yi', 'yf', 'zi', 'zf', 'ti', 'tf', 'E', 'ParticleID', 'PDG'}


