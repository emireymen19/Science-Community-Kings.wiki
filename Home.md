import geopandas as gpd
import matplotlib.pyplot as plt

# Türkiye'nin geometrik verilerini GeoPandas ile yükleyelim
world = gpd.read_file(gpd.datasets.get_path('naturalearth_lowres'))

# Sadece Türkiye'yi seçelim
turkey = world[world.name == "Turkey"]

# Haritayı çizdirme
turkey.plot(color='lightblue', edgecolor='black')

# Harita başlığı
plt.title("Türkiye Haritası")

# Haritayı göster
plt.show()

