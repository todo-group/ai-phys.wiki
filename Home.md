# ai.phys manual [知の物理学研究センターワークステーションマニュアル]

## Hostname ホスト名

* ai.phys.s.u-tokyo.ac.jp (login server ログインサーバ)
  * only accepts SSH from inside UTokyo / 東大内からのみSSH可
  * only accepts public key authentication / 公開鍵認証のみ
* ai-c01 (CPU server)
* ai-g01 (GPGPU server)
* ai-g02 (GPGPU server)
* ai-g03 (GPGPU server)

## Compilers, Libraries, etc / コンパイラ、ライブラリ、他

* gcc 7.3 (gcc, g++, gfortran)
* intel 19.0 (icc, icpc, ifort)
* cmake
* python2, python3 including numpy, scipy, matplotlib, etc
* boost, eigen3, fftw, hdf5, etc
* alps, lammps, etc

## Batch system / バッチシステム

* https://slurm.schedmd.com/quickstart.html