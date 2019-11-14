# ai.phys manual [知の物理学研究センターワークステーションマニュアル]

## Hostname ホスト名

* ai.phys.s.u-tokyo.ac.jp (login server ログインサーバ)
  * only accepts SSH from inside UTokyo / 東大内からのみSSH可
  * only accepts public key authentication / 公開鍵認証のみ
* ai-c01 (CPU server)
* ai-g01 (GPGPU server)
  * NVIDIA Titan V x 2
* ai-g02 (GPGPU server)
  * NVIDIA Titan V x 2
* ai-g03 (GPGPU server)
  * NVIDIA Titan V x 2

## Compilers, Libraries, etc / コンパイラ、ライブラリ、他

* gcc 7.3 (gcc, g++, gfortran)
* intel 19.0 (icc, icpc, ifort)
* cuda 10.0
* cmake
* python2, python3 including numpy, scipy, matplotlib, etc
* boost, eigen3, fftw, hdf5, etc
* alps, lammps, etc

## Batch system / バッチシステム

* https://slurm.schedmd.com/quickstart.html
* List of partitions
  * PartitionName=debug Nodes=ai,ai-c01,ai-g[01-03] Default=YES MaxTime=1:00:00
  * PartitionName=batch Nodes=ai-c01,ai-g[01-03] Default=NO MaxTime=24:00:00
  * PartitionName=gpu Nodes=ai-g[01-03] Default=NO MaxTime=24:00:00
