* Download and extract the source code or type in the terminal:

      git clone https://github.com/artemvlas/qmicroz

* Arch Linux (or similar) users can simply run the script: _scripts/make_install.sh_
* Or do it yourself:

      mkdir build
      cd build
      cmake .. -DCMAKE_BUILD_TYPE=Release
      make -j$(nproc)

      [optional] sudo make install