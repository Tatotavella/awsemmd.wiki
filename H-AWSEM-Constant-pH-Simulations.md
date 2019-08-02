This guide will show you how to set up a Constant pH Simulation in AWSEM. During this type of simulation the charge of certain residues will change in response to global pH (set up as a parameter) and local environment. By default we assume that residues E,D,K,R and H are the ones that modify its charge during the simulation but it can be easily modified. It is assumed that you know how to run a basic AWSEM simulation and in particular that you are familiar with the AWSEM Electrostatics module.  

To run a Constant pH simulation in AWSEM you have to activate the module called H+AWSEM. You can do that by adding the following to the file fix_backbone_coeff.data  

[H+AWSEM]  
2.5  
5 20  
0 1 1 1 1  
D E K R H C Y X Z  
4.0 4.5 10.6 12.0 6.4 8.3 11.0 3.5 9.0  
3.357 3.357 3.357 3.357 3.357 3.357 3.357 3.357 3.357  
10.0 10.0 10.0 10.0 10.0 10.0 10.0 10.0 10.0  
0.1 0.1 0.1 0.1 0.1 0.1 0.1 0.1 0.1  
5.0 5.0 5.0 5.0 5.0 5.0 5.0 5.0 5.0  
0.749 0.429 0.112 0.112 0.096 0.5 0.5 0.5 0.5  
0.1 0.1 0.1 0.1 0.1 0.1 0.1 0.1 0.1  
4.580 4.580 4.580 4.580 4.580 4.580 4.580 4.580 4.580  
0.1 0.1 0.1 0.1 0.1 0.1 0.1 0.1 0.1  
7.0 7.0 7.0 7.0 7.0 7.0 7.0 7.0 7.0  
  
What do these numbers mean? Here are the details  

[H+AWSEM]  
pH  
freqMC freqOUT  
FLAGS: pka_list term_ph term_elec term_pol term_nopol  
Reference Letters ....  
Reference pKas ... In the same order as the letters. Everything below is in the order of the letters  
Electro Strength  
Electro Screening  
Polar Counting Decay  
Polar Penalty Strength  
Polar Penalty Decay  
Polar Penalty Cutoff Neighbors  
Non Polar Counting Decay  
Non Polar Penalty Strength  
Non Polar Penalty Decay  
Non Polar Penalty Cutoff Neighbors  
  
The most important numbers are the first three: pH, freqMC and freqOUT. The first one sets the pH at which the simulation is going to be run. The second one sets the frequency at which charges are attempted to change. The algorithm to make this decision is the Metropolis-Monte Carlo. Then, freqOUT regulates the frequency at which information is written to the output files MC.state and MC.log.

Besides turning the H+AWSEM module ON you have to turn the Electrostatics module also.




