# Linux
## Steps to compile perf/LibPerfApp tools:
-	Compile the library first with simple `make`
-	versions > v0.54: `cd perf` and `make`
-	versions <= v0.54: `cd LibPerfApp` and `make`
-	`ipsec_perf` command should appear in the current folder

## Running perf/LibPerfApp tools:
-	For example, on Intel® Xeon® E5 v4 processors without AVX512: `./ipsec_perf --no-avx512 > file.txt`
-	For example, on Intel® Atom® processors with SSE only: `./ipsec_perf --no-avx512 --no-avx2 --no-avx > file.txt`
-	See `./ipsec_perf -h` for more information
-	Use `ipsec_diff_tool.py` to compare two result files `./ipsec_diff_tool.py file_1.txt file_2.txt`
-	To display results in form of a linear equation (slope & intercept): `./ipsec_diff_tool.py -a file_1.txt`
-	The performance of a specific algorithm can be benchmarked using --cipher-algo, --hash-algo and --aead-algo.

# Windows
## Steps to compile perf/LibPerfApp tools:
-	Compile the library first with simple `nmake /f win_x64.mak`
-	versions > v0.54: `cd perf` and `nmake /f win_x64.mak`
-	versions <= v0.54: `cd LibPerfApp` and `nmake /f win_x64.mak`
-	`ipsec_perf.exe` should appear in the current folder
-	`ipsec_diff_tool.py` is a Python script and it doesn't require any compilation

## Running perf/LibPerfApp tools:
-	For example, on Intel® Xeon® E5 v4 processors without AVX512: `ipsec_perf.exe --no-avx512 > file.txt`
-	For example, on Intel® Atom® processors with SSE only: `ipsec_perf.exe --no-avx512 --no-avx2 --no-avx > file.txt`
-	See `ipsec_perf.exe -h` for more information
-	Use `ipsec_diff_tool.py` to compare two result files `ipsec_diff_tool.py file_1.txt file_2.txt`
-	To display results in form of a linear equation (slope & intercept): `ipsec_diff_tool.py -a file_1.txt`
-	The performance of a specific algorithm can be benchmarked using --cipher-algo, --hash-algo and --aead-algo.

