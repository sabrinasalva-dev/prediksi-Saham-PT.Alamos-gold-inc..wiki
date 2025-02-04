***- PT. ALAMOS GOLD.INC -***

PT ALAMOS GOLD INC merupakan suatu perusahaan yang bergerak dibidang industri pertambangan khususnya dibidang "emas". perusahaan ini sendiri telah diatur Oleh Business Corporation Act (Ontario) sehingga perusahaan tersebut resmi. perusahaan ini didirikan Toronto, Canada. saham pada perusahaan ini telah terdaftar Bursa Efek Toronto (TSX:AGI) dan Bursa Efek New York (NYSE:AGI). 
alasan saya mengambil perusahaan ini adalar, perusahaan ini saham bergerak secara terus meningkat sehingga dapat dikelola dengan baik, dengan menggunakan metode simulasi monte Carlo saya lebih mudas mensimulasikan prediksi saham tersebut. 
 
kita akan melihat terlebih dahulu harga sahamnya sehingga dapat diolah, namun disini arena saya menggunakan payton jadi harus instal terlebih dahulu.

```
!pip install pandas-datareader #digunakan untuk menginstal library pandas-datareader, yang digunakan untuk mengambil data keuangan dari berbagai sumber seperti Yahoo Finance, Google Finance, dan lainnya.
!pip install yfinance #digunakan untuk menginstal library yfinance, yang memungkinkan Anda mengambil data saham dari Yahoo Finance.
```
<img width="1192" alt="Screenshot 2025-02-04 at 7 43 02 AM" src="https://github.com/user-attachments/assets/066db8df-38d0-48ef-9d44-0f13c2adc27d" />

sehingga akan muncul tampilan seperti ini 

```
import math
import pandas_datareader as web
import pandas as pd
import numpy as np
import yfinance as yf
import matplotlib.pyplot as plt
import seaborn as sns
from scipy.stats import norm
import yfinance as yf
from datetime import datetime, timedelta
from scipy.stats import kstest
```

```
# Ambil data historis saham
df = yf.download('AGI', start='2023-12-12', end='2024-12-13')
df
```
[*********************100%***********************]  1 of 1 completed
