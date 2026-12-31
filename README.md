# Game Bub arcade releases

[Open Game Bub Catalog](https://asturur.github.io/gamebub-catalog/) · [Application source](https://github.com/asturur/gamebub-catalog)

This repository supplies the Game Bub Rev 4 bitstreams, firmware metadata and MRA definitions for the catalog. The initial collection comes from [build 53017072982](https://github.com/asturur/test_b_2/actions/runs/53017072982) of JTCORES at 974bb073c. It excludes all eight cores containing beta MRAs. A successful build alone does not establish hardware compatibility with every listed set.

## Add a core

Commit its release directory at the root on main. Keep the bitstream and JSON metadata from the same build. Preserve the upstream filenames and alternatives.

    twin16/
      core.json
      files.json
      settings.json
      jttwin16.bit
      mra/
        Vulcan Venture (new).mra
        _alternatives/…

Only publish files cleared for distribution. Do not include MAME archives, assembled ROMs, beta keys or beta releases. Retain the authorship and license notices in the files. See [JTCORES](https://github.com/jotego/jtcores) for the upstream project and [the source revision for this build](https://github.com/asturur/test_b_2/tree/974bb073c42caff9cd669eba00ba0ba7ca000a1e).

The publish workflow builds the catalog and installation ZIPs from these directories. Users provide their own compatible game dumps locally.
