CC = /usr/bin/gcc
HIPCC = /public/software/compiler/dtk/dtk-22.04.2/bin/hipcc  ##/public/software/compiler/rocm/rocm-3.9.1/bin/hipcc
HOST_CPU_FLAGS ?= -mcpu=native -mtune=native
CFLAGS =  -fopenmp -fopenmp-simd -g -w -O3 -ffp-contract=fast -fno-math-errno -fno-trapping-math ${HOST_CPU_FLAGS} -I..
MPI = -I /opt/hpc/software/mpi/hpcx/v2.7.4/gcc-7.3.1/include
LIB = -L /opt/hpc/software/mpi/hpcx/v2.7.4/gcc-7.3.1/lib -lmpi    
SRC ?= ../src/mixedprecisionloadbalanceUWshcu/mixedloaduwshcu.cpp

all: 
	${HIPCC} ${CFLAGS} ${MPI} ${LIB} ${SRC} -o uwshcu.exe
#run:
#	./uwshcu.o 4 4 4 4 1 -v -p
clean:
	-rm uwshcu*
