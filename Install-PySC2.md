
Reference:

1. https://zhuanlan.zhihu.com/p/28434323

### [StarCraft II Client](https://github.com/Blizzard/s2client-proto#linux-packages)

```bash
# password iagreetotheeula
wget http://blzdistsc2-a.akamaihd.net/Linux/SC2.4.1.2.60604_2018_05_16.zip
# unzip
unzip -P iagreetotheeula SC2.4.1.2.60604_2018_05_16.zip
# download maps
wget http://blzdistsc2-a.akamaihd.net/MapPacks/Ladder2017Season1.zip
wget http://blzdistsc2-a.akamaihd.net/MapPacks/Ladder2017Season2.zip
wget http://blzdistsc2-a.akamaihd.net/MapPacks/Ladder2017Season3_Updated.zip
wget http://blzdistsc2-a.akamaihd.net/MapPacks/Ladder2017Season4.zip
wget http://blzdistsc2-a.akamaihd.net/MapPacks/Ladder2018Season1.zip
wget http://blzdistsc2-a.akamaihd.net/MapPacks/Ladder2018Season2_Updated.zip
wget http://blzdistsc2-a.akamaihd.net/MapPacks/Melee.zip
wget https://github.com/deepmind/pysc2/releases/download/v1.2/mini_games.zip
# unzip maps
unzip -P iagreetotheeula Ladder2017Season1.zip -d StarCraftII/Maps
unzip -P iagreetotheeula Ladder2017Season2.zip -d StarCraftII/Maps
unzip -P iagreetotheeula Ladder2017Season3_Updated.zip -d StarCraftII/Maps
unzip -P iagreetotheeula Ladder2017Season4.zip -d StarCraftII/Maps
unzip -P iagreetotheeula Ladder2018Season1.zip -d StarCraftII/Maps
unzip -P iagreetotheeula Ladder2018Season2_Updated.zip -d StarCraftII/Maps
unzip -P iagreetotheeula Melee.zip -d StarCraftII/Maps
unzip -P iagreetotheeula mini_games.zip -d StarCraftII/Maps
```

### [PySC2 - StarCraft II Learning Environment](https://github.com/deepmind/pysc2)

```bash
pip install pysc2==1.2
#pip install git+https://github.com/deepmind/pysc2
```

### [OpenAI Baselines](https://github.com/openai/baselines)

```bash
pip install git+https://github.com/openai/baselines

sudo apt update && sudo apt-get install cmake libopenmpi-dev python3-dev zlib1g-dev -y
```

### [OpenAI Gym](https://github.com/openai/gym)

```bash
git clone git@github.com:openai/gym.git
cd gym
pip install -e .
```

### [pysc2 examples](https://github.com/chris-chris/pysc2-examples)

```bash
git clone https://github.com/chris-chris/pysc2-examples.git
```