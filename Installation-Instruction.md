# Installation
Do not forget to install ffmpeg and to add it to your PATH.
## Dependencies
### Installing ffmpeg on MacOS
```bash
brew install ffmpeg
```
Source: https://formulae.brew.sh/formula/ffmpeg

## SCDL
There are various methods for installing scdl:

#### Install with PIP
```
pip3 install scdl
```
Update:
```
pip3 install scdl --upgrade
```

#### Install from the github repo
```
pip3 install git+https://github.com/flyingrub/scdl
```
Update:
```
pip3 install git+https://github.com/flyingrub/scdl --upgrade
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

### Authentication

* Find your OAuth token by visiting SoundCloud after logging in and watching any of the browsers requests to the SoundCloud API, the token will be under the `Authorization` header of any of these requests
* Place OAuth token in the [config file](https://github.com/flyingrub/scdl/wiki/Installation-Instruction/#config-file-locations)
* You need to have this set to be able to use the `me` option
* If you have a GO+ account it will allow you to download songs in 256 kbps AAC quality, and songs which are only available with GO+

### Config file locations
* Windows: `C:\Users\username\.config\scdl\scdl.cfg`
* Mac/Linux: `~/.config/scdl/scdl.cfg`
* If `XDG_CONFIG_HOME` is set: `$XDG_CONFIG_HOME/scdl/scdl.cfg`