cygwin

установить модули

gcc-core, gcc-g++
make или ninja
cmake
git
ruby (в INAV часто нужен для генерации настроек)
pthread обычно уже часть среды

вариант установки модулей
/cygdrive/c/Downloads/setup-x86_64.exe (путь к установщику cygwin) -q -P ruby,make,cmake,gcc-core,gcc-g++,ninja,git,python

cd /cygdrive/c/Documents/Metaway/inavMoon/build_sitl_win
cmake --build . --target SITL

билд будет в bin

./SITL.elf.exe --serialport=COM10 --serialuart=3 --baudrate=420000 --stopbits=One --parity=None