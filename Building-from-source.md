* Download and extract the source code **or** type in the terminal:

      git clone https://github.com/artemvlas/qmicroz

* Arch Linux (or similar) users can simply run the script: _scripts/make_install.sh_
* Or do it yourself:

      # Set `-DBUILD_SHARED_LIBS=ON` for SHARED lib build, `=OFF` for STATIC

      mkdir build
      cd build
      cmake .. -DCMAKE_BUILD_TYPE=Release -DBUILD_SHARED_LIBS=ON
      make -j2

      [optional] sudo make install