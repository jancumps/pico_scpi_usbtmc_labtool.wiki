# Programmer guide
[SCPI commands and LabVIEW driver blocks](https://community.element14.com/technologies/test-and-measurement/b/blog/posts/pst-program-the-pico-scpi-labtool) are documented on element14 community.  
![image](https://github.com/jancumps/pico_scpi_usbtmc_labtool/assets/5400863/63deaa03-be4c-4276-925c-e9a5601f88d1)

# SCPI function reference

## gpio out
`DIGI:OUT# 0|1`  
`DIGI:OUT#?`  
0: 22 (led on pico-eurocard)  
1: 14  
2: 15
## gpio in
`DIGI:INP#?`  
0: 20  
1: 21  
2: 27 (button on pico-eurocard)  
## adc
`ANA:INP#:RAW?`  
0: ADC0 GP26  
1: ADC2 GP28  
## high definition adc (16 bit ADS1115)
`ANA:HIRES:INP#:RAW?`  
0: AIN0  
1: AIN1  
2: AIN2  
3: AIN3  
## pwm
`ANA:OUTP#:RAW <0:4095>`  
`ANA:OUTP#:RAW?`  
0: GP16  
1: GP17  
2: GP18  

# SCPI reference: device specific registers  
## digital input:
`STATus:OPERation:DIGItal:INPut:CONDition?`  
`STATus:OPERation:DIGItal:INPut:PTRansition`  
`STATus:OPERation:DIGItal:INPut:PTRansition?`  
`STATus:OPERation:DIGItal:INPut:NTRansition`  
`STATus:OPERation:DIGItal:INPut:NTRansition?`  
`STATus:OPERation:DIGItal:INPut:EVENt?`  
`STATus:OPERation:DIGItal:INPut:ENABle`  
`STATus:OPERation:DIGItal:INPut:ENABle?`  
0: 20  
1: 21  
2: 27 (button on pico-eurocard)  

fanout: OPER[0]  

# contributing

check the [project backlog](https://github.com/users/jancumps/projects/4) for pending work

## branches
- maintenance branch: main
- development branch for next release: develop-set-5

Both branches can be updated with pull requests from this repository or (preferred) your personal fork.  
When working on a new feature, base the feature branch in your fork on the development branch for the next release, and create pull request that targets this repository's development branch.  
When working on a bug fix, base the feature branch in your fork on the maintenance branch main, and create pull request that targets this repository's main.  
[Sync your fork](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/syncing-a-fork) often. Also before starting a feature or creating a pull request.  
