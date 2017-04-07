# Prerequisites

My pi didn't have git and was out of date:

```
sudo apt-get update
sudo apt-get install git
```

Need the media player:

```
sudo apt-get mplayer
```

Now get the doorbell projects:

```
mkdir projects
cd projects
git clone https://github.com/bradxn/doorbell.git
```

## To make changes from the Mac:

To get rmate working, on the Mac in a terminal, run:
```
ssh -R 52698:127.0.0.1:52698 pi@192.168.1.6
```
(But change the IP address to match the pi).

On the PI, run:
```
rmate <file-to-edit>
```
