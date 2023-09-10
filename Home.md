s3 on 1hdd ext4


 ./warp mixed --host=localhost:9200 --access-key= --secret-key= --autoterm
warp: Benchmark data written to "warp-mixed-2023-09-10[140410]-PNtY.csv.zst"                                                                                                                                         
Mixed operations.
Operation: DELETE, 9%, Concurrency: 20, Ran 4m16s.
 * Throughput: 0.44 obj/s

Operation: GET, 45%, Concurrency: 20, Ran 4m16s.
 * Throughput: 20.26 MiB/s, 2.03 obj/s

Operation: PUT, 13%, Concurrency: 20, Ran 4m13s.
 * Throughput: 6.54 MiB/s, 0.65 obj/s

Operation: STAT, 31%, Concurrency: 20, Ran 4m16s.
 * Throughput: 1.39 obj/s

Cluster Total: 26.43 MiB/s, 4.45 obj/s over 4m17s.


./warp mixed --host=localhost:9200 --access-key= --secret-key= --autoterm
warp: Benchmark data written to "warp-mixed-2023-09-10[152329]-b9P3.csv.zst"                                                                                                                                         
Mixed operations.
Operation: DELETE, 10%, Concurrency: 20, Ran 3m59s.
 * Throughput: 1.68 obj/s

Operation: GET, 45%, Concurrency: 20, Ran 4m14s.
 * Throughput: 71.48 MiB/s, 7.15 obj/s

Operation: PUT, 14%, Concurrency: 20, Ran 4m9s.
 * Throughput: 24.84 MiB/s, 2.48 obj/s

Operation: STAT, 30%, Concurrency: 20, Ran 4m8s.
 * Throughput: 4.84 obj/s

Cluster Total: 94.60 MiB/s, 15.83 obj/s over 4m11s.
