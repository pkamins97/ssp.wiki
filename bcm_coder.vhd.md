# bcm_coder.vhd
Układ, który moduluje częstotliwość zegara w zależności od sygnału wejściowego. Jeśli na wejście podamy '1', to częstotliwość zegara jest dzielona przez 2 i sygnał ten jest podawany na wyjście. Dla wejścia '0' częstotliwość zegara jest dzielona przez 4.
Komponenty:
* [freq_divx2.vhd](https://github.com/pkamins97/ssp/wiki/freq_divx2.vhd)
* [freq_divx4.vhd](https://github.com/pkamins97/ssp/wiki/freq_divx4.vhd)