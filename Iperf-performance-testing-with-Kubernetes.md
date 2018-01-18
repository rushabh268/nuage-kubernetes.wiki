Start the server Pod:

```kubectl run iperf-server-3 --image=networkstatic/iperf3 --restart=Never --port=5001 -- -s```

Start the Client Pod:

```kubectl run iperf-client --image=networkstatic/iperf3 --restart=Never -- -c 70.70.0.128 -P 15```

Where 70.70.0.128 is the Server pod IP 

Get the results:   kubectl logs po/iperf-client
```Connecting to host 70.70.0.128, port 5201
[  4] local 70.70.0.104 port 41494 connected to 70.70.0.128 port 5201
[  6] local 70.70.0.104 port 41496 connected to 70.70.0.128 port 5201
[  8] local 70.70.0.104 port 41498 connected to 70.70.0.128 port 5201
[ 10] local 70.70.0.104 port 41500 connected to 70.70.0.128 port 5201
[ 12] local 70.70.0.104 port 41502 connected to 70.70.0.128 port 5201
[ 14] local 70.70.0.104 port 41504 connected to 70.70.0.128 port 5201
[ 16] local 70.70.0.104 port 41506 connected to 70.70.0.128 port 5201
[ 18] local 70.70.0.104 port 41508 connected to 70.70.0.128 port 5201
[ 20] local 70.70.0.104 port 41510 connected to 70.70.0.128 port 5201
[ 22] local 70.70.0.104 port 41512 connected to 70.70.0.128 port 5201
[ 24] local 70.70.0.104 port 41514 connected to 70.70.0.128 port 5201
[ 26] local 70.70.0.104 port 41516 connected to 70.70.0.128 port 5201
[ 28] local 70.70.0.104 port 41518 connected to 70.70.0.128 port 5201
[ 30] local 70.70.0.104 port 41520 connected to 70.70.0.128 port 5201
[ 32] local 70.70.0.104 port 41522 connected to 70.70.0.128 port 5201
[ ID] Interval           Transfer     Bandwidth       Retr  Cwnd
[  4]   0.00-1.00   sec  73.6 MBytes   617 Mbits/sec   41    262 KBytes       
[  6]   0.00-1.00   sec  70.9 MBytes   595 Mbits/sec   46    262 KBytes       
[  8]   0.00-1.00   sec  71.5 MBytes   600 Mbits/sec    0    291 KBytes       
[ 10]   0.00-1.00   sec  60.1 MBytes   504 Mbits/sec    4    253 KBytes       
[ 12]   0.00-1.00   sec  81.3 MBytes   682 Mbits/sec    0    420 KBytes       
[ 14]   0.00-1.00   sec  61.8 MBytes   518 Mbits/sec    0    355 KBytes       
[ 16]   0.00-1.00   sec  55.6 MBytes   466 Mbits/sec    0    317 KBytes       
[ 18]   0.00-1.00   sec  70.3 MBytes   590 Mbits/sec    0    314 KBytes       
[ 20]   0.00-1.00   sec  65.7 MBytes   551 Mbits/sec    0    355 KBytes       
[ 22]   0.00-1.00   sec  67.5 MBytes   566 Mbits/sec   46    283 KBytes       
[ 24]   0.00-1.00   sec  59.3 MBytes   498 Mbits/sec   40    239 KBytes       
[ 26]   0.00-1.00   sec  48.3 MBytes   405 Mbits/sec   29    225 KBytes       
[ 28]   0.00-1.00   sec  62.2 MBytes   521 Mbits/sec    1    268 KBytes       
[ 30]   0.00-1.00   sec  60.1 MBytes   504 Mbits/sec   37    277 KBytes       
[ 32]   0.00-1.00   sec  56.0 MBytes   470 Mbits/sec   65    280 KBytes       
[SUM]   0.00-1.00   sec   964 MBytes  8.09 Gbits/sec  309             
- - - - - - - - - - - - - - - - - - - - - - - - -
[  4]   1.00-2.00   sec  77.4 MBytes   649 Mbits/sec   92    192 KBytes       
[  6]   1.00-2.00   sec  82.1 MBytes   689 Mbits/sec   46    268 KBytes       
[  8]   1.00-2.00   sec  94.0 MBytes   788 Mbits/sec  273    130 KBytes       
[ 10]   1.00-2.00   sec  63.4 MBytes   531 Mbits/sec   46    262 KBytes       
[ 12]   1.00-2.00   sec  82.7 MBytes   694 Mbits/sec   88    451 KBytes       
[ 14]   1.00-2.00   sec  65.9 MBytes   553 Mbits/sec    0    773 KBytes       
[ 16]   1.00-2.00   sec  61.2 MBytes   513 Mbits/sec    0    724 KBytes       
[ 18]   1.00-2.00   sec  90.6 MBytes   760 Mbits/sec    0    613 KBytes       
[ 20]   1.00-2.00   sec  65.2 MBytes   547 Mbits/sec  100    724 KBytes       
[ 22]   1.00-2.00   sec  68.0 MBytes   570 Mbits/sec   45    399 KBytes       
[ 24]   1.00-2.00   sec  74.4 MBytes   624 Mbits/sec    0    347 KBytes       
[ 26]   1.00-2.00   sec  42.9 MBytes   360 Mbits/sec    0    319 KBytes       
[ 28]   1.00-2.00   sec  63.0 MBytes   529 Mbits/sec    8    258 KBytes       
[ 30]   1.00-2.00   sec  65.8 MBytes   552 Mbits/sec   46    367 KBytes       
[ 32]   1.00-2.00   sec  58.6 MBytes   491 Mbits/sec    0    370 KBytes       
[SUM]   1.00-2.00   sec  1.03 GBytes  8.85 Gbits/sec  744             
- - - - - - - - - - - - - - - - - - - - - - - - -
[  4]   2.00-3.00   sec  83.8 MBytes   703 Mbits/sec   45    348 KBytes       
[  6]   2.00-3.00   sec  79.1 MBytes   663 Mbits/sec  127    263 KBytes       
[  8]   2.00-3.00   sec  95.1 MBytes   797 Mbits/sec   46    350 KBytes       
[ 10]   2.00-3.00   sec  52.6 MBytes   441 Mbits/sec   46    326 KBytes       
[ 12]   2.00-3.00   sec  74.3 MBytes   623 Mbits/sec   20    542 KBytes       
[ 14]   2.00-3.00   sec  72.2 MBytes   606 Mbits/sec    0   1.08 MBytes       
[ 16]   2.00-3.00   sec  65.5 MBytes   549 Mbits/sec   17    816 KBytes       
[ 18]   2.00-3.00   sec   106 MBytes   887 Mbits/sec   90    823 KBytes       
[ 20]   2.00-3.00   sec  64.7 MBytes   543 Mbits/sec    0    780 KBytes       
[ 22]   2.00-3.00   sec  70.5 MBytes   591 Mbits/sec    0    498 KBytes       
[ 24]   2.00-3.00   sec  68.4 MBytes   574 Mbits/sec    0    429 KBytes       
[ 26]   2.00-3.00   sec  34.1 MBytes   286 Mbits/sec    0    390 KBytes       
[ 28]   2.00-3.00   sec  65.7 MBytes   551 Mbits/sec    0    388 KBytes       
[ 30]   2.00-3.00   sec  74.8 MBytes   627 Mbits/sec   92    374 KBytes       
[ 32]   2.00-3.00   sec  59.6 MBytes   500 Mbits/sec    0    456 KBytes       
[SUM]   2.00-3.00   sec  1.04 GBytes  8.94 Gbits/sec  483             
- - - - - - - - - - - - - - - - - - - - - - - - -
[  4]   3.00-4.00   sec  88.3 MBytes   740 Mbits/sec   17    315 KBytes       
[  6]   3.00-4.00   sec  75.4 MBytes   633 Mbits/sec  122    310 KBytes       
[  8]   3.00-4.00   sec   107 MBytes   900 Mbits/sec   73    299 KBytes       
[ 10]   3.00-4.00   sec  58.4 MBytes   490 Mbits/sec    0    416 KBytes       
[ 12]   3.00-4.00   sec  71.4 MBytes   599 Mbits/sec    0    618 KBytes       
[ 14]   3.00-4.00   sec  74.9 MBytes   628 Mbits/sec  111   1.20 MBytes       
[ 16]   3.00-4.00   sec  59.2 MBytes   496 Mbits/sec    0    860 KBytes       
[ 18]   3.00-4.00   sec  97.1 MBytes   814 Mbits/sec    0    870 KBytes       
[ 20]   3.00-4.00   sec  57.5 MBytes   482 Mbits/sec    0    823 KBytes       
[ 22]   3.00-4.00   sec  68.0 MBytes   570 Mbits/sec    0    575 KBytes       
[ 24]   3.00-4.00   sec  74.0 MBytes   620 Mbits/sec    0    486 KBytes       
[ 26]   3.00-4.00   sec  35.3 MBytes   296 Mbits/sec    0    444 KBytes       
[ 28]   3.00-4.00   sec  67.9 MBytes   569 Mbits/sec   46    476 KBytes       
[ 30]   3.00-4.00   sec  67.7 MBytes   568 Mbits/sec    0    471 KBytes       
[ 32]   3.00-4.00   sec  61.8 MBytes   518 Mbits/sec    0    532 KBytes       
[SUM]   3.00-4.00   sec  1.04 GBytes  8.92 Gbits/sec  369             
- - - - - - - - - - - - - - - - - - - - - - - - -
[  4]   4.00-5.00   sec  92.1 MBytes   773 Mbits/sec   92    294 KBytes       
[  6]   4.00-5.00   sec  76.6 MBytes   642 Mbits/sec  116    322 KBytes       
[  8]   4.00-5.00   sec   106 MBytes   887 Mbits/sec   46    351 KBytes       
[ 10]   4.00-5.00   sec  63.1 MBytes   529 Mbits/sec   41    494 KBytes       
[ 12]   4.00-5.00   sec  71.1 MBytes   596 Mbits/sec    0    683 KBytes       
[ 14]   4.00-5.00   sec  71.2 MBytes   598 Mbits/sec    0   1.23 MBytes       
[ 16]   4.00-5.00   sec  58.9 MBytes   494 Mbits/sec    0    904 KBytes       
[ 18]   4.00-5.00   sec  97.0 MBytes   814 Mbits/sec   92    909 KBytes       
[ 20]   4.00-5.00   sec  56.9 MBytes   478 Mbits/sec    0    867 KBytes       
[ 22]   4.00-5.00   sec  68.5 MBytes   575 Mbits/sec    0    642 KBytes       
[ 24]   4.00-5.00   sec  77.1 MBytes   647 Mbits/sec    0    547 KBytes       
[ 26]   4.00-5.00   sec  36.1 MBytes   303 Mbits/sec    0    497 KBytes       
[ 28]   4.00-5.00   sec  68.6 MBytes   576 Mbits/sec    0    550 KBytes       
[ 30]   4.00-5.00   sec  68.5 MBytes   575 Mbits/sec    0    545 KBytes       
[ 32]   4.00-5.00   sec  64.6 MBytes   542 Mbits/sec    0    602 KBytes       
[SUM]   4.00-5.00   sec  1.05 GBytes  9.03 Gbits/sec  387             
- - - - - - - - - - - - - - - - - - - - - - - - -
[  4]   5.00-6.00   sec  82.2 MBytes   689 Mbits/sec    0    389 KBytes       
[  6]   5.00-6.00   sec  70.6 MBytes   592 Mbits/sec  130    218 KBytes       
[  8]   5.00-6.00   sec  95.6 MBytes   802 Mbits/sec  125    276 KBytes       
[ 10]   5.00-6.00   sec  66.4 MBytes   557 Mbits/sec    0    557 KBytes       
[ 12]   5.00-6.00   sec  71.0 MBytes   596 Mbits/sec    0    733 KBytes       
[ 14]   5.00-6.00   sec  71.2 MBytes   598 Mbits/sec    0   1.25 MBytes       
[ 16]   5.00-6.00   sec  60.0 MBytes   504 Mbits/sec    0    937 KBytes       
[ 18]   5.00-6.00   sec  86.8 MBytes   728 Mbits/sec    0    941 KBytes       
[ 20]   5.00-6.00   sec  58.6 MBytes   492 Mbits/sec    0    898 KBytes       
[ 22]   5.00-6.00   sec  68.1 MBytes   571 Mbits/sec    0    692 KBytes       
[ 24]   5.00-6.00   sec  74.6 MBytes   626 Mbits/sec    0    597 KBytes       
[ 26]   5.00-6.00   sec  44.6 MBytes   374 Mbits/sec    0    537 KBytes       
[ 28]   5.00-6.00   sec  69.9 MBytes   586 Mbits/sec    0    605 KBytes       
[ 30]   5.00-6.00   sec  69.0 MBytes   579 Mbits/sec    0    602 KBytes       
[ 32]   5.00-6.00   sec  65.5 MBytes   549 Mbits/sec    0    651 KBytes       
[SUM]   5.00-6.00   sec  1.03 GBytes  8.84 Gbits/sec  255             
- - - - - - - - - - - - - - - - - - - - - - - - -
[  4]   6.00-7.00   sec  72.7 MBytes   610 Mbits/sec    0    405 KBytes       
[  6]   6.00-7.00   sec  67.5 MBytes   566 Mbits/sec   46    210 KBytes       
[  8]   6.00-7.00   sec  74.0 MBytes   620 Mbits/sec   92    236 KBytes       
[ 10]   6.00-7.00   sec  65.9 MBytes   553 Mbits/sec   46    571 KBytes       
[ 12]   6.00-7.00   sec  66.8 MBytes   561 Mbits/sec    0    748 KBytes       
[ 14]   6.00-7.00   sec  67.5 MBytes   566 Mbits/sec    0   1.26 MBytes       
[ 16]   6.00-7.00   sec  62.8 MBytes   527 Mbits/sec    0    945 KBytes       
[ 18]   6.00-7.00   sec  72.1 MBytes   605 Mbits/sec    0    945 KBytes       
[ 20]   6.00-7.00   sec  63.1 MBytes   529 Mbits/sec    0    908 KBytes       
[ 22]   6.00-7.00   sec  67.3 MBytes   564 Mbits/sec  105    700 KBytes       
[ 24]   6.00-7.00   sec  72.1 MBytes   605 Mbits/sec    0    608 KBytes       
[ 26]   6.00-7.00   sec  57.8 MBytes   485 Mbits/sec    0    545 KBytes       
[ 28]   6.00-7.00   sec  67.3 MBytes   564 Mbits/sec    0    624 KBytes       
[ 30]   6.00-7.00   sec  66.5 MBytes   558 Mbits/sec   46    620 KBytes       
[ 32]   6.00-7.00   sec  65.2 MBytes   547 Mbits/sec    0    668 KBytes       
[SUM]   6.00-7.00   sec  1009 MBytes  8.46 Gbits/sec  335             
- - - - - - - - - - - - - - - - - - - - - - - - -
[  4]   7.00-8.00   sec  75.3 MBytes   632 Mbits/sec    0    440 KBytes       
[  6]   7.00-8.00   sec  70.1 MBytes   588 Mbits/sec    0    304 KBytes       
[  8]   7.00-8.00   sec  79.7 MBytes   669 Mbits/sec    0    321 KBytes       
[ 10]   7.00-8.00   sec  66.8 MBytes   560 Mbits/sec    0    610 KBytes       
[ 12]   7.00-8.00   sec  70.8 MBytes   594 Mbits/sec    0    775 KBytes       
[ 14]   7.00-8.00   sec  68.8 MBytes   577 Mbits/sec    0   1.28 MBytes       
[ 16]   7.00-8.00   sec  66.2 MBytes   556 Mbits/sec    0    971 KBytes       
[ 18]   7.00-8.00   sec  76.8 MBytes   644 Mbits/sec    0    957 KBytes       
[ 20]   7.00-8.00   sec  64.8 MBytes   544 Mbits/sec    0    934 KBytes       
[ 22]   7.00-8.00   sec  68.3 MBytes   573 Mbits/sec    0    730 KBytes       
[ 24]   7.00-8.00   sec  72.1 MBytes   604 Mbits/sec    0    628 KBytes       
[ 26]   7.00-8.00   sec  56.7 MBytes   476 Mbits/sec    0    588 KBytes       
[ 28]   7.00-8.00   sec  68.3 MBytes   573 Mbits/sec    0    655 KBytes       
[ 30]   7.00-8.00   sec  69.2 MBytes   580 Mbits/sec    0    654 KBytes       
[ 32]   7.00-8.00   sec  67.8 MBytes   568 Mbits/sec    0    700 KBytes       
[SUM]   7.00-8.00   sec  1.02 GBytes  8.74 Gbits/sec    0             
- - - - - - - - - - - - - - - - - - - - - - - - -
[  4]   8.00-9.00   sec  82.4 MBytes   691 Mbits/sec    0    475 KBytes       
[  6]   8.00-9.00   sec  75.6 MBytes   634 Mbits/sec    0    359 KBytes       
[  8]   8.00-9.00   sec  90.0 MBytes   755 Mbits/sec   46    370 KBytes       
[ 10]   8.00-9.00   sec  68.4 MBytes   574 Mbits/sec    0    658 KBytes       
[ 12]   8.00-9.00   sec  69.9 MBytes   586 Mbits/sec    0    808 KBytes       
[ 14]   8.00-9.00   sec  68.8 MBytes   577 Mbits/sec    0   1.29 MBytes       
[ 16]   8.00-9.00   sec  61.8 MBytes   518 Mbits/sec    0    998 KBytes       
[ 18]   8.00-9.00   sec  82.8 MBytes   694 Mbits/sec    0    972 KBytes       
[ 20]   8.00-9.00   sec  60.9 MBytes   511 Mbits/sec    0    964 KBytes       
[ 22]   8.00-9.00   sec  68.6 MBytes   576 Mbits/sec   92    759 KBytes       
[ 24]   8.00-9.00   sec  75.5 MBytes   633 Mbits/sec   46    466 KBytes       
[ 26]   8.00-9.00   sec  50.3 MBytes   422 Mbits/sec    0    631 KBytes       
[ 28]   8.00-9.00   sec  68.9 MBytes   578 Mbits/sec    0    694 KBytes       
[ 30]   8.00-9.00   sec  69.0 MBytes   579 Mbits/sec   46    692 KBytes       
[ 32]   8.00-9.00   sec  67.1 MBytes   563 Mbits/sec    0    739 KBytes       
[SUM]   8.00-9.00   sec  1.04 GBytes  8.89 Gbits/sec  230             
- - - - - - - - - - - - - - - - - - - - - - - - -
[  4]   9.00-10.00  sec  81.8 MBytes   686 Mbits/sec    0    539 KBytes       
[  6]   9.00-10.00  sec  68.6 MBytes   576 Mbits/sec   92    274 KBytes       
[  8]   9.00-10.00  sec  94.4 MBytes   792 Mbits/sec    0    375 KBytes       
[ 10]   9.00-10.00  sec  64.9 MBytes   545 Mbits/sec    0    696 KBytes       
[ 12]   9.00-10.00  sec  67.8 MBytes   569 Mbits/sec    0    838 KBytes       
[ 14]   9.00-10.00  sec  67.5 MBytes   566 Mbits/sec    0   1.31 MBytes       
[ 16]   9.00-10.00  sec  61.5 MBytes   516 Mbits/sec    0   1020 KBytes       
[ 18]   9.00-10.00  sec  89.6 MBytes   752 Mbits/sec   92    707 KBytes       
[ 20]   9.00-10.00  sec  60.9 MBytes   511 Mbits/sec    0    986 KBytes       
[ 22]   9.00-10.00  sec  66.3 MBytes   556 Mbits/sec   92    786 KBytes       
[ 24]   9.00-10.00  sec  64.4 MBytes   540 Mbits/sec   74    367 KBytes       
[ 26]   9.00-10.00  sec  51.8 MBytes   434 Mbits/sec    0    658 KBytes       
[ 28]   9.00-10.00  sec  66.7 MBytes   559 Mbits/sec    0    729 KBytes       
[ 30]   9.00-10.00  sec  67.0 MBytes   562 Mbits/sec    0    726 KBytes       
[ 32]   9.00-10.00  sec  64.8 MBytes   544 Mbits/sec    0    769 KBytes       
[SUM]   9.00-10.00  sec  1.01 GBytes  8.71 Gbits/sec  350             
- - - - - - - - - - - - - - - - - - - - - - - - -
[ ID] Interval           Transfer     Bandwidth       Retr
[  4]   0.00-10.00  sec   810 MBytes   679 Mbits/sec  287             sender
[  4]   0.00-10.00  sec   805 MBytes   675 Mbits/sec                  receiver
[  6]   0.00-10.00  sec   737 MBytes   618 Mbits/sec  725             sender
[  6]   0.00-10.00  sec   733 MBytes   615 Mbits/sec                  receiver
[  8]   0.00-10.00  sec   907 MBytes   761 Mbits/sec  701             sender
[  8]   0.00-10.00  sec   902 MBytes   757 Mbits/sec                  receiver
[ 10]   0.00-10.00  sec   630 MBytes   528 Mbits/sec  183             sender
[ 10]   0.00-10.00  sec   625 MBytes   524 Mbits/sec                  receiver
[ 12]   0.00-10.00  sec   727 MBytes   610 Mbits/sec  108             sender
[ 12]   0.00-10.00  sec   722 MBytes   605 Mbits/sec                  receiver
[ 14]   0.00-10.00  sec   690 MBytes   579 Mbits/sec  111             sender
[ 14]   0.00-10.00  sec   683 MBytes   573 Mbits/sec                  receiver
[ 16]   0.00-10.00  sec   613 MBytes   514 Mbits/sec   17             sender
[ 16]   0.00-10.00  sec   606 MBytes   509 Mbits/sec                  receiver
[ 18]   0.00-10.00  sec   869 MBytes   729 Mbits/sec  274             sender
[ 18]   0.00-10.00  sec   863 MBytes   724 Mbits/sec                  receiver
[ 20]   0.00-10.00  sec   618 MBytes   519 Mbits/sec  100             sender
[ 20]   0.00-10.00  sec   612 MBytes   514 Mbits/sec                  receiver
[ 22]   0.00-10.00  sec   681 MBytes   571 Mbits/sec  380             sender
[ 22]   0.00-10.00  sec   676 MBytes   567 Mbits/sec                  receiver
[ 24]   0.00-10.00  sec   712 MBytes   597 Mbits/sec  160             sender
[ 24]   0.00-10.00  sec   706 MBytes   592 Mbits/sec                  receiver
[ 26]   0.00-10.00  sec   458 MBytes   384 Mbits/sec   29             sender
[ 26]   0.00-10.00  sec   453 MBytes   380 Mbits/sec                  receiver
[ 28]   0.00-10.00  sec   668 MBytes   561 Mbits/sec   55             sender
[ 28]   0.00-10.00  sec   663 MBytes   556 Mbits/sec                  receiver
[ 30]   0.00-10.00  sec   678 MBytes   568 Mbits/sec  267             sender
[ 30]   0.00-10.00  sec   672 MBytes   564 Mbits/sec                  receiver
[ 32]   0.00-10.00  sec   631 MBytes   529 Mbits/sec   65             sender
[ 32]   0.00-10.00  sec   626 MBytes   525 Mbits/sec                  receiver
[SUM]   0.00-10.00  sec  10.2 GBytes  8.75 Gbits/sec  3462             sender
[SUM]   0.00-10.00  sec  10.1 GBytes  8.68 Gbits/sec                  receiver
iperf Done.
```


Start multiple servers and clients:

```
kubectl run iperf-server --image=networkstatic/iperf3 --restart=Never --port=5001 -- -s; kubectl run iperf-server-2 --image=networkstatic/iperf3 --restart=Never --port=5001 -- -s; kubectl run iperf-server-3 --image=networkstatic/iperf3 --restart=Never --port=5001 -- -s
```

```
kubectl run iperf-client --image=networkstatic/iperf3 --restart=Never -- -c 70.70.0.156 -P 12; kubectl run iperf-client-2 --image=networkstatic/iperf3 --restart=Never -- -c 70.70.0.87 -P 12; kubectl run iperf-client-3 --image=networkstatic/iperf3 --restart=Never -- -c 70.70.0.128 -P 12
```

```
kubectl logs po/iperf-client; kubectl logs po/iperf-client-2; kubectl logs po/iperf-client-3```
```

Performance tuning parameters:

```
ethtool -N <uplink port> rx-flow-hash udp4 sdfn
 
echo ffffffff > /sys/class/net/<uplink port>/queues/rx-$i/rps_cpus

ifconfig <container vport> txqueuelen 10000

```
