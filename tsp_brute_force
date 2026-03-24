import itertools

def tsp_brute_force(distances):
    n = len(distances)
    # Membuat daftar kota yang akan dikunjungi selain kota awal (index 0)
    cities = list(range(1, n))
    
    min_distance = float('inf')
    best_route = []

    # Menghasilkan semua permutasi rute yang mungkin
    permutations = itertools.permutations(cities)

    for route in permutations:
        current_distance = 0
        current_city = 0

        # Menghitung jarak untuk permutasi rute saat ini
        for next_city in route:
            current_distance += distances[current_city][next_city]
            current_city = next_city

        # Menambahkan jarak perjalanan kembali ke kota awal
        current_distance += distances[current_city][0]

        # Memperbarui rute terbaik jika jarak lebih kecil dari min_distance sebelumnya
        if current_distance < min_distance:
            min_distance = current_distance
            # Menyimpan rute lengkap: Kota 0 -> Rute -> Kota 0
            best_route = [0] + list(route) + [0]

    return min_distance, best_route

# Input array 2D jarak antar 4 kota sesuai studi kasus
distances = [
    [0, 10, 15, 20],
    [10, 0, 35, 25],
    [15, 35, 0, 30],
    [20, 25, 30, 0]
]

# Eksekusi fungsi
min_dist, optimal_route = tsp_brute_force(distances)

print(f"Jarak minimum yang ditemukan: {min_dist}")
print(f"Rute optimal: {optimal_route}")
