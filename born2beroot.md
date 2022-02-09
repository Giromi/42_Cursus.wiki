
# Details
## Installion of Debian in Virtual box
<img width="800" alt="Screen Shot 2022-02-08 at 3 39 39 PM" src="https://user-images.githubusercontent.com/60354633/152932313-fa6ab1c0-41b8-4f12-ae0d-af2316a241f8.png">

: To input encrypt password for protect logical volume.





### what does this means?

/root : 최상위 마운트 파티션으로 최상위 디렉토리 비교적 크기가 작은 /bin, /etc를 포함

swap : 1G
용량의 경우 최소 256MB이며 권장은 RAM 크기의 2배 이상
/swap : 스왑 파티션으로 가상 메모리로 사용되는 파티션
실제 물리적인 램이 부족할 때 대신 사용됨
/root와 함께 반드시 필요한 파티션
home : 1G
용량의 경우 최소 100MB이며 필요에 맞춰 조절
/home : 사용자 계정 파티션으로 사용자 계정이 위치함
웹 호스팅 서비를 할 경우 해당 파티션의 용량을 가능한 한 크게 설정해야 함
var : 1G
용량의 경우 최소 30MB이며 권장의 경우 2~3GB
/var : 로그 파일 파티션으로 시스템의 로그 파일들이 저장됨
로그 파일들로 인해 하드 공간을 많이 차지하기 때문에 디스크 용량 부족으로 인해 시스템이 마비되지 않도록 처리하는 것이 필요
tmp : 1G
최소 용량은 40MB
/tmp : 임시 파티션으로 임시 파일들을 저장하거나 시스템에서 임시로 작업을 진행할 때 사용하는 파티션
멀티미디어 프로그램의 경우 이미지 파일을 해당 디렉토리에 임시로 저장
var/log : 남은 용량
/var/log : 프로그램 로그파일들이 따로 저장되는 디렉토리
그 외에는 /var와 동일





## Setting the ssh

### installation of ssh

```
$ su
$ (password)
```

```
# apt-get install openssh-server
```
If ssh is installed already, You just skip next step.

### Check ssh status

<img width="800" alt="image" src="https://user-images.githubusercontent.com/60354633/152948501-35231029-718e-4f1e-8546-7af284c9fdb9.png">



# Theory

### What is different debian or CentOS?
- both are linux OS
- centOS :

  - for company
  - The patch is slow because of supporting for community not red-hot when issues come out.
  - RPM format, yum/dnf package manager

- debian : 

  - for person
  - The manual is wirten detail due to distribution what debian is made by community.
  - DEB format, dpkg/apt package manager

### The difference between apt and aptitude
There are tools in managing package apt, dpkg and aptitude.

1. apt \
: 

2. dpkg \
: 

3. aptitude \
:





