***- PT. ALAMOS GOLD.INC -***

PT ALAMOS GOLD INC merupakan suatu perusahaan yang bergerak dibidang industri pertambangan khususnya dibidang "emas". perusahaan ini sendiri telah diatur Oleh Business Corporation Act (Ontario) sehingga perusahaan tersebut resmi. perusahaan ini didirikan Toronto, Canada. saham pada perusahaan ini telah terdaftar Bursa Efek Toronto (TSX:AGI) dan Bursa Efek New York (NYSE:AGI). 
alasan saya mengambil perusahaan ini adalar, perusahaan ini saham bergerak secara terus meningkat sehingga dapat dikelola dengan baik, dengan menggunakan metode simulasi monte Carlo saya lebih mudas mensimulasikan prediksi saham tersebut. 
 
kita akan melihat terlebih dahulu harga sahamnya sehingga dapat diolah, namun disini arena saya menggunakan payton jadi harus instal terlebih dahulu.
saya mengambil data dari tanggal 13 Desember 2023 sampai 12 Desember 2024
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
output: 

[*********************100%***********************]  1 of 1 completed
<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead tr th {
        text-align: left;
    }

    .dataframe thead tr:last-of-type th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr>
      <th>Price</th>
      <th>Close</th>
      <th>High</th>
      <th>Low</th>
      <th>Open</th>
      <th>Volume</th>
    </tr>
    <tr>
      <th>Ticker</th>
      <th>AGI</th>
      <th>AGI</th>
      <th>AGI</th>
      <th>AGI</th>
      <th>AGI</th>
    </tr>
    <tr>
      <th>Date</th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>2023-12-12</th>
      <td>13.078034</td>
      <td>13.436336</td>
      <td>13.048175</td>
      <td>13.366667</td>
      <td>3608900</td>
    </tr>
    <tr>
      <th>2023-12-13</th>
      <td>13.924025</td>
      <td>13.953884</td>
      <td>13.048174</td>
      <td>13.137750</td>
      <td>4279700</td>
    </tr>
    <tr>
      <th>2023-12-14</th>
      <td>13.814543</td>
      <td>14.272373</td>
      <td>13.705062</td>
      <td>14.182798</td>
      <td>4013400</td>
    </tr>
    <tr>
      <th>2023-12-15</th>
      <td>13.575676</td>
      <td>13.864308</td>
      <td>13.545817</td>
      <td>13.864308</td>
      <td>6063500</td>
    </tr>
    <tr>
      <th>2023-12-18</th>
      <td>13.585628</td>
      <td>13.814543</td>
      <td>13.535864</td>
      <td>13.724968</td>
      <td>2708900</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>2024-12-06</th>
      <td>19.059999</td>
      <td>19.459999</td>
      <td>18.920000</td>
      <td>19.459999</td>
      <td>1445700</td>
    </tr>
    <tr>
      <th>2024-12-09</th>
      <td>19.540001</td>
      <td>20.040001</td>
      <td>19.480000</td>
      <td>19.520000</td>
      <td>2324000</td>
    </tr>
    <tr>
      <th>2024-12-10</th>
      <td>19.520000</td>
      <td>20.020000</td>
      <td>19.500000</td>
      <td>19.750000</td>
      <td>1544500</td>
    </tr>
    <tr>
      <th>2024-12-11</th>
      <td>20.379999</td>
      <td>20.450001</td>
      <td>19.590000</td>
      <td>19.650000</td>
      <td>1820100</td>
    </tr>
    <tr>
      <th>2024-12-12</th>
      <td>19.549999</td>
      <td>20.150000</td>
      <td>19.549999</td>
      <td>19.950001</td>
      <td>1850200</td>
    </tr>
  </tbody>
</table>
<p>253 rows × 5 columns</p>
</div>

kemudian menampilkan 5 data awal kita menggunakan 

```
df.head()
```
output:

<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead tr th {
        text-align: left;
    }

    .dataframe thead tr:last-of-type th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr>
      <th>Price</th>
      <th>Close</th>
      <th>High</th>
      <th>Low</th>
      <th>Open</th>
      <th>Volume</th>
    </tr>
    <tr>
      <th>Ticker</th>
      <th>AGI</th>
      <th>AGI</th>
      <th>AGI</th>
      <th>AGI</th>
      <th>AGI</th>
    </tr>
    <tr>
      <th>Date</th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>2023-12-12</th>
      <td>13.078034</td>
      <td>13.436336</td>
      <td>13.048175</td>
      <td>13.366667</td>
      <td>3608900</td>
    </tr>
    <tr>
      <th>2023-12-13</th>
      <td>13.924025</td>
      <td>13.953884</td>
      <td>13.048174</td>
      <td>13.137750</td>
      <td>4279700</td>
    </tr>
    <tr>
      <th>2023-12-14</th>
      <td>13.814543</td>
      <td>14.272373</td>
      <td>13.705062</td>
      <td>14.182798</td>
      <td>4013400</td>
    </tr>
    <tr>
      <th>2023-12-15</th>
      <td>13.575676</td>
      <td>13.864308</td>
      <td>13.545817</td>
      <td>13.864308</td>
      <td>6063500</td>
    </tr>
    <tr>
      <th>2023-12-18</th>
      <td>13.585628</td>
      <td>13.814543</td>
      <td>13.535864</td>
      <td>13.724968</td>
      <td>2708900</td>
    </tr>
  </tbody>
</table>
</div>

***Mencari Tipe & Jumlah Ukuran Data***
```
df.info()
```
output:

<img width="443" alt="Screenshot 2025-02-04 at 8 23 08 AM" src="https://github.com/user-attachments/assets/d630eccf-4645-4b8f-8394-3f07152a1070" />


```
df.shape
```
output:

(253, 5)

**Histogram Harga Pentupan**

```
plt.figure(figsize=(14, 7))
plt.plot(df['Close'], label='Close Price')
plt.title('Close Price History')
plt.xlabel('Date')
plt.ylabel('Close Price in USD ($)')
plt.legend(loc='upper left')
plt.show()
```
output: 

![Close Price History](https://github.com/user-attachments/assets/54da26f8-6d61-42ba-9864-e446b619527b)


***Distribusi Harga dengan mengunakkan metode Monte Carlo***
```
# Define Monte Carlo Simulation Class
class MonteCarlo:
    def __init__(self, ticker, start_date, end_date, days, sim):
        self.ticker = ticker
        self.start_date = start_date
        self.end_date = end_date
        self.noOfSimulations = sim
        self.noOfDays = days
        self.data = None
        self.simulations = None

        self.import_stock_data()
        self.calc_log_returns()
        self.volatility_calc()

    def import_stock_data(self):
        stock = yf.Ticker(self.ticker)
        self.data = stock.history(start=self.start_date, end=self.end_date)

    def calc_log_returns(self):
        self.data['Log Returns'] = np.log(self.data['Close'] / self.data['Close'].shift(1))

    def volatility_calc(self):
        self.volatility = self.data['Log Returns'].std()
        self.mean_price = self.data['Close'].mean()

    def simulate(self):
        last_price = self.data['Close'].iloc[-1]
        simulations = np.zeros((self.noOfSimulations, self.noOfDays))
        for i in range(self.noOfSimulations):
            daily_returns = np.random.normal(0, self.volatility, self.noOfDays)
            simulations[i] = last_price * np.exp(np.cumsum(daily_returns))
        self.simulations = simulations

    def results(self):
        if self.simulations is None:
            raise ValueError("Simulasi belum dijalankan. Jalankan `simulate()` terlebih dahulu.")
        
        # Harga prediksi dan interval kepercayaan
        predicted_prices = self.simulations[:, -1]  # Harga prediksi pada hari terakhir
        mean_predicted_price = np.mean(predicted_prices)
        lower_bound_95 = np.percentile(predicted_prices, 2.5)
        upper_bound_95 = np.percentile(predicted_prices, 97.5)

        # Harga aktual
        actual_price = self.data['Close'].iloc[-1]

        # Perbandingan
        print(f"Simulasi Monte Carlo untuk {self.ticker} selesai.")
        print(f"Harga Aktual: {actual_price:.2f}")
        print(f"Harga Prediksi Rata-Rata: {mean_predicted_price:.2f}")
        print(f"Interval Kepercayaan 95%: ({lower_bound_95:.2f}, {upper_bound_95:.2f})")

        if actual_price < lower_bound_95 or actual_price > upper_bound_95:
            print("Harga aktual berada di luar interval kepercayaan. Ini menunjukkan volatilitas tinggi.")
        else:
            print("Harga aktual berada dalam interval kepercayaan. Ini menunjukkan stabilitas.")

        # Plot hasil simulasi
        self.plot_simulation(actual_price, mean_predicted_price, lower_bound_95, upper_bound_95)

        # Test Normality using KS Test and Jarque-Bera Test
        self.normality_test()

    def plot_simulation(self, actual_price, mean_predicted_price, lower_bound_95, upper_bound_95):
        # Visualisasi distribusi harga prediksi
        predicted_prices = self.simulations[:, -1]

        plt.figure(figsize=(10, 6))
        plt.hist(predicted_prices, bins=50, color='skyblue', alpha=0.7)
        plt.axvline(actual_price, color='red', linestyle='solid', linewidth=2, label=f"Harga Aktual: {actual_price:.2f}")
        plt.axvline(mean_predicted_price, color='orange', linestyle='dashed', linewidth=2, label=f"Rata-Rata Prediksi: {mean_predicted_price:.2f}")
        plt.axvline(lower_bound_95, color='green', linestyle='dashed', linewidth=2, label=f"Lower Bound (95%): {lower_bound_95:.2f}")
        plt.axvline(upper_bound_95, color='green', linestyle='dashed', linewidth=2, label=f"Upper Bound (95%): {upper_bound_95:.2f}")
        plt.title(f"Distribusi Harga Prediksi Monte Carlo untuk {self.ticker}")
        plt.xlabel("Harga Prediksi (USD)")
        plt.ylabel("Frekuensi")
        plt.legend()
        plt.grid()
        plt.show()

    def normality_test(self):
        # Perform Kolmogorov-Smirnov test for normality
        log_returns = self.data['Log Returns'].dropna()
        mean = log_returns.mean()
        std = log_returns.std()
        
        stat, p_value_ks = kstest(log_returns, 'norm', args=(mean, std))
        print(f"KS Statistic: {stat}, p-value: {p_value_ks}")
        if p_value_ks > 0.05:
            print("Data mengikuti distribusi normal (gagal tolak H0).")
        else:
            print("Data tidak mengikuti distribusi normal (tolak H0).")
        
        # Perform Jarque-Bera test for skewness and kurtosis
        jb_stat, jb_p_value = jarque_bera(log_returns)
        print(f"Jarque-Bera Statistic: {jb_stat}, p-value: {jb_p_value}")
        if jb_p_value > 0.05:
            print("Data mengikuti distribusi normal (gagal tolak H0) berdasarkan Jarque-Bera.")
        else:
            print("Data tidak mengikuti distribusi normal (tolak H0) berdasarkan Jarque-Bera.")

# Penggunaan contoh
tickers = ["AGI"]

for ticker in tickers:
    simulation = MonteCarlo(
        ticker=ticker,
        start_date="2023-12-12",
        end_date="2024-12-13",
        days=5,
        sim=1000
    )
    simulation.simulate()  # Jalankan simulasi
    simulation.results()   # Tampilkan hasil dan visualisasi
```
output:

Simulasi Monte Carlo untuk AGI selesai.

Harga Aktual: 19.55

Harga Prediksi Rata-Rata: 19.56

Interval Kepercayaan 95%: (17.71, 21.42)

Harga aktual berada dalam interval kepercayaan. Ini menunjukkan stabilitas.

![Distribusi](https://github.com/user-attachments/assets/04f70ccd-b081-4dd9-ba89-0268b8ee90d2)

KS Statistic: 0.04808632599894802, p-value: 0.5876663417370136
Data mengikuti distribusi normal (gagal tolak H0).
Jarque-Bera Statistic: 5.0262508955642025, p-value: 0.08101463612089731
Data mengikuti distribusi normal (gagal tolak H0) berdasarkan Jarque-Bera.

***Log Return*** 

```
def log_returns(stock_data):

    # Assuming you're interested in the 'Close' prices
    log_returns = np.log(1 + stock_data['Close'].pct_change())
    log_returns = log_returns[1:]
    
    return log_returns
```

```
# Hitung log returns
log_return = log_returns(df)

# Tampilkan beberapa data terakhir
print(log_return.tail())

# Plot log returns
plt.figure(figsize=(10, 6))
plt.plot(log_return, label='Log Returns')
plt.title(f'Log Returns of AGI Since 2023-12-12')
plt.xlabel('Date')
plt.ylabel('Log Returns')
plt.legend()
plt.grid(True)
plt.show()
```
<img width="167" alt="Screenshot 2025-02-04 at 8 27 03 AM" src="https://github.com/user-attachments/assets/67ec4aea-7a0a-47dc-b985-c8d9b5f3ba9d" />

![Log Retuns](https://github.com/user-attachments/assets/24ba9ba0-168b-4fa6-a827-99588a512d0f)

```
df['Return'] = df['Close'].pct_change()
```

```
from scipy.stats import norm
import seaborn as sns
import matplotlib.pyplot as plt

# Menghapus nilai NaN dari data return
returns = df['Return'].dropna()

# Histogram dengan KDE (Kernel Density Estimate)
plt.figure(figsize=(14, 7))
sns.histplot(returns, bins=50, kde=True, stat="density", color="blue", label="Histogram Return")

# Distribusi Normal (Mean & Std Dev dari Data Return)
mean, std = returns.mean(), returns.std()
xmin, xmax = plt.xlim()
x = np.linspace(xmin, xmax, 100)
p = norm.pdf(x, mean, std)
plt.plot(x, p, 'k', linewidth=2, label="Distribusi Normal")

plt.title('Histogram Return Saham dengan Distribusi Normal')
plt.xlabel('Return')
plt.ylabel('Density')
plt.legend(loc='upper right')
plt.show()
```
![Distribusi Logreturns](https://github.com/user-attachments/assets/859a0de8-681d-4580-9442-bec80b63b29c)
```

***Menghitung MAPE***
```
import yfinance as yf
import pandas as pd
import numpy as np

# 1. Ambil Data Harga Saham
df = yf.download('AGI', start='2023-12-12', end='2024-12-13')
df['Harga Saham'] = df['Close']

# 2. Hitung Return dan Volatilitas
df['Return'] = df['Harga Saham'].pct_change()
df['Volatilitas'] = df['Return'].rolling(window=20).std()  # Volatilitas 20 hari
df.dropna(inplace=True)

# 3. Simulasikan Harga Saham (Monte Carlo)
np.random.seed(123)
n_days = len(df)
simulated_prices = []
predicted_prices = [df['Harga Saham'].iloc[0]]  # Mulai dari harga awal

for _ in range(n_days - 1):
    random_shock = np.random.normal(0, df['Volatilitas'].mean())
    new_price = predicted_prices[-1] * (1 + df['Return'].mean() + random_shock)
    predicted_prices.append(new_price)

df['Harga Saham Prediksi'] = predicted_prices

# 4. Hitung Absolute Percentage Error (APE)
df['APE'] = np.abs((df['Harga Saham Prediksi'] - df['Harga Saham']) / df['Harga Saham'])

# 5. Hitung MAPE (Mean Absolute Percentage Error)
mape = df['APE'].mean() * 100

# 6. Tampilkan Tabel
df.reset_index(inplace=True)
df_tabel = df[['Harga Saham', 'Return', 'Volatilitas', 'Harga Saham Prediksi', 'APE']]

# Cetak hasil
print(df_tabel)
print(f"\nMAPE: {mape:.2f}%")
```
<img width="534" alt="Screenshot 2025-02-04 at 8 33 59 AM" src="https://github.com/user-attachments/assets/192f658f-f54b-45d4-a51a-0d019ef288d6" />
