# Installation
Do not forget to install ffmpeg and to add it to your PATH (especially on Windows).

The pip repository version of scdl is outdated you will have to install it directly from the github repo : 
```
pip3 install git+https://github.com/flyingrub/scdl
```

### Using OS Specific package manager
#### Arch Linux

```
yay -S soundcloud-dl-git
```

#### Gentoo

```
layman -fa glicOne
sudo emerge -av net-misc/scdl
```

### Update
 `pip3 install git+https://github.com/flyingrub/scdl --upgrade`

### Authentication
> Soundcloud has banned all our client_id so we cannot use authentication for now.

* This allows scdl to access to your user profile data.
* You need to have this set to be able to use the `me` option

