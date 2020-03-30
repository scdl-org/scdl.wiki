# Installation
Do not forget to install ffmpeg and to add it to your PATH (especially on Windows) 

```
pip3 install git+https://github.com/flyingrub/scdl
```

### Arch Linux

```
yay -S soundcloud-dl-git
```

### Gentoo

```
layman -fa glicOne
sudo emerge -av net-misc/scdl
```

(Optional) Setup your path and your auth_token in `$HOME/.config/scdl/scdl.cfg`

### Authentication
> Soundcloud has banned all our client_id so we cannot use authentication for now.

* This allows scdl to access to your user profile data.
* You need to have this set to be able to use the `me` option