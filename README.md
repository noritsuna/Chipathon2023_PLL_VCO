# gf180_pll
Analog PLL testbench

* input : 8MHz
* output : 48MHz
* VDD : 3.3V

# Files
* pll_bench - PLL and its benchmark
* pfd, pfd2 - PFD 
* cp - Charge pump
* lf, lf2 - Loop filter
* ctrlsel - Vctrl selector
  * tmg -Transmission gate
* vco - VCO
  * inv_bias - Special inverter for the ring oscillator
* fdiv - Buffer and Clock divider
* sw - Output switch

# WSL Image
We provide a WSL image with an environment set up to run the circuit diagrams, simulations, layouts, DRC, and LVS mentioned above.  

- [Image for circuit diagrams, simulations, layouts, and LVS](https://www.noritsuna.jp/download/ubuntu2204_chipathon2023_gf180.tar.xz)
    - ID: ishi-kai
    - Pass: ishi-kai

## Installing WSL Images
`wsl --import-in-place ubuntu2204_chipathon2023_gf180 .\ubuntu2204_chipathon2023_gf180\ext4.vhdx`

The above command will be recognised. To execute it, please use the included "ubuntu2204_chipathon2023_gf180.lnk".  


## Deleting WSL Images
Please note that image files will also be deleted.  

`wsl --unregister ubuntu2204_chipathon2023_gf180`
