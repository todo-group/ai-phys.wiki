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
* openmpi 3.1 (mpicc, mpicxx, mpif90)
  * デフォルトでは mpi* は intel compiler を呼び出します。gcc を使いたい場合は ```source /home/materiapps-gcc/env.sh``` を実行してください
* cuda 10.0
* cmake 3.15
* python 2.7, python3.6 including numpy, scipy, matplotlib, etc
* boost, eigen3, fftw, hdf5, etc
* alps, lammps, etc

## Batch system / バッチシステム

* https://slurm.schedmd.com/quickstart.html
* List of partitions
  * PartitionName=debug Nodes=ai,ai-c01,ai-g[01-03] Default=YES MaxTime=1:00:00
  * PartitionName=batch Nodes=ai-c01,ai-g[01-03] Default=NO MaxTime=24:00:00
  * PartitionName=gpu Nodes=ai-g[01-03] Default=NO MaxTime=24:00:00
* 簡単な使い方
  * ```sinfo```: パーティション(バッチキュー)の一覧と状態の取得
    ```
    $ sinfo 
    PARTITION AVAIL  TIMELIMIT  NODES  STATE NODELIST
    debug*       up    1:00:00      5   idle ai,ai-c01,ai-g[01-03]
    batch        up 1-00:00:00      4   idle ai-c01,ai-g[01-03]
    gpu          up 1-00:00:00      3   idle ai-g[01-03]
    ```

    もっと詳しく、ノード毎、パーティション毎に表示
    ```
    $ sinfo -N -l
    NODELIST   NODES PARTITION       STATE CPUS    S:C:T MEMORY TMP_DISK WEIGHT AVAIL_FE REASON              
    ai             1    debug*        idle   24   2:12:1  95285        0      1   (null) none                
    ai-c01         1     batch        idle   24   2:12:1  95285        0      1   (null) none                
    ai-c01         1    debug*        idle   24   2:12:1  95285        0      1   (null) none                
    ai-g01         1       gpu        idle   24   2:12:1  95285        0      1   (null) none                
    ...
    ```
  * ```squeue```: ジョブの一覧と状態の取得
  * ```sbatch```: ジョブの投入
    * ジョブスクリプトファイル(例: submit.sh)を作成して、```sbatch submit.sh```を実行
    * ジョブスクリプトの例
      * シリアルジョブ(1プロセス1スレッド)用のスクリプトファイル
        ```
        #!/bin/bash
        #SBATCH --job-name=myjob
        #SBATCH --output=myjob.out
        #SBATCH --ntasks=1
        #SBATCH --time=10:00
        srun a.out
        ```
        ```--jobname```

