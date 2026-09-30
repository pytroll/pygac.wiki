Here are the TLEs we found for the (A)VHRR satellites. The TLEs files are as complete as we possible with the data we have. For the older satellite (noaa 5, noaa 6, tiros-n in particular), the tle epochs are sometimes spaced one week or more unfortunately.

- [TLE_metopa.txt](https://github.com/user-attachments/files/32183111/TLE_metopa.txt)
- [TLE_metopb.txt](https://github.com/user-attachments/files/32183119/TLE_metopb.txt)
- [TLE_metopc.txt](https://github.com/user-attachments/files/32183121/TLE_metopc.txt)
- [TLE_noaa5.txt](https://github.com/user-attachments/files/32867034/TLE_noaa5.txt)
- [TLE_noaa6.txt](https://github.com/user-attachments/files/32867031/TLE_noaa6.txt)
- [TLE_noaa7.txt](https://github.com/user-attachments/files/32867028/TLE_noaa7.txt)
- [TLE_noaa8.txt](https://github.com/user-attachments/files/32867019/TLE_noaa8.txt)
- [TLE_noaa9.txt](https://github.com/user-attachments/files/32867018/TLE_noaa9.txt)
- [TLE_noaa10.txt](https://github.com/user-attachments/files/32867014/TLE_noaa10.txt)
- [TLE_noaa11.txt](https://github.com/user-attachments/files/32867011/TLE_noaa11.txt)
- [TLE_noaa12.txt](https://github.com/user-attachments/files/32014382/TLE_noaa12.txt)
- [TLE_noaa14.txt](https://github.com/user-attachments/files/32014384/TLE_noaa14.txt)
- [TLE_noaa15.txt](https://github.com/user-attachments/files/32014386/TLE_noaa15.txt)
- [TLE_noaa16.txt](https://github.com/user-attachments/files/32183128/TLE_noaa16.txt)
- [TLE_noaa17.txt](https://github.com/user-attachments/files/32014389/TLE_noaa17.txt)
- [TLE_noaa18.txt](https://github.com/user-attachments/files/32014390/TLE_noaa18.txt)
- [TLE_noaa19.txt](https://github.com/user-attachments/files/32014391/TLE_noaa19.txt)
- [TLE_tirosn.txt](https://github.com/user-attachments/files/32014392/TLE_tirosn.txt)

# Addition of synthetic TLEs build from TBUS, 2026-09-29

In order to reduce gaps in the tle archives, that is periods without any TLEs at all, we decided to generate synthetic TLEs from TBUS  files. Using converted TBUS elements, plus interpolating the mean motion and drag from the surrounding TLEs, we create 61 synthetic TLEs, split between NOAA-9 (30), NOAA-6 (25) and NOAA-8 (6).

# TAI Fix, 2026-09-09

It was discovered that some records, mainly in noaa9, 10, and 11 were contaminated with epoch expressed in TAI instead of UTC, leading to an offset of 24 to 26 seconds for the incriminated period (1987–1988).

Hence, we have run a script to detect and correct the problematic epochs: 
[tle_quality.py](https://github.com/user-attachments/files/32235173/tle_quality.py)

# Legacy versions

- [TLE_tirosn.txt](https://github.com/pytroll/pygac/files/14754976/TLE_tirosn.txt) full operational lifetime
- [TLE_noaa5.txt](https://github.com/pytroll/pygac/files/14754989/TLE_noaa5.txt) full operational lifetime
- [TLE_noaa6.txt](https://github.com/pytroll/pygac/files/14754993/TLE_noaa6.txt) full operational lifetime
- [TLE_noaa7.txt](https://github.com/pytroll/pygac/files/14754994/TLE_noaa7.txt) full operational lifetime
- [TLE_noaa8.txt](https://github.com/pytroll/pygac/files/14754995/TLE_noaa8.txt) full operational lifetime
- [TLE_noaa9.txt](https://github.com/pytroll/pygac/files/14754997/TLE_noaa9.txt) full operational lifetime
- [TLE_noaa10.txt](https://github.com/pytroll/pygac/files/14666203/TLE_noaa10.txt)
- [TLE_noaa11.txt](https://github.com/pytroll/pygac/files/14666204/TLE_noaa11.txt)
- [TLE_noaa12.txt](https://github.com/pytroll/pygac/files/14755008/TLE_noaa12.txt) full operational lifetime
- [TLE_noaa14.txt](https://github.com/pytroll/pygac/files/14755019/TLE_noaa14.txt) full operational lifetime
- [TLE_noaa15.txt](https://github.com/pytroll/pygac/files/14666981/TLE_noaa15.txt) from 1998-05-13 to 2024-03-17
- [TLE_noaa16.txt](https://github.com/pytroll/pygac/files/14666213/TLE_noaa16.txt)
- [TLE_noaa17.txt](https://github.com/pytroll/pygac/files/14666215/TLE_noaa17.txt)
- [TLE_noaa18.txt](https://github.com/pytroll/pygac/files/14667034/TLE_noaa18.txt) from 2005-05-20 to 2024-03-17
- [TLE_noaa19.txt](https://github.com/pytroll/pygac/files/14667006/TLE_noaa19.txt) from 2009-02-06 to 2024-03-17
- [TLE_metopa.txt](https://github.com/pytroll/pygac/files/14694868/TLE_metopa.txt)
- [TLE_metopb.txt](https://github.com/pytroll/pygac/files/14694873/TLE_metopb.txt)
- [TLE_metopc.txt](https://github.com/pytroll/pygac/files/14694888/TLE_metopc.txt)


