# Setup instructions

1. Make the script executable:
```bash
chmod +x rovarsprak
```
2. Make sure you have **Python 3** installed:
```bash
python3 --version
```
3. Run on a UNIX based system

## Usage

The following options are supported:
  `-m "message"` -> Translates a message provided directly on the command line from Swedish to Rovarsprak.
  `--in INPUT_FILE` and `--out OUTPUT_FILE` -> Specify an input and output file for translation.
  `-r` -> Reverses the translation, translates from Rovarsprak to Swedish.
  `--daemonize` -> Runs the script as a daemon, only file based translations are supported in daemon mode.

## Test by running these commands and compare output:

**Translate a direct message:**
```bash
./rovarsprak -m "Ahoy matey"
# Output:
Ahohoy momatotey
```

**Translate from file:**
```bash
./rovarsprak --in svenska --out rovar
cat svenska
# Output:
Du ska ga pa plankan
cat rovar
# Output:
DoDu soskoka goga popa poplolanonkokanon
```

**Reverse translation:**
```bash
./rovarsprak -r --in rovar --out svenska
cat svenska
# Output:
Akta sa du inte blir kolhalad
cat rovar
# Output:
Akoktota sosa dodu inontote bobloliror kokololhohaloladod
```

**Run as a daemon and trigger translation with SIGHUP:**

```bash
./rovarsprak --daemonize --in svenska --out rovar
cat svenska
# Output:
jag ar en daemon
cat rovar
# Output: Nothing, it's empty.
kill -SIGHUP `pidof rovarsprak`
# On Linux only; on macOS, find PID with `ps aux | grep rovarsprak` instead
cat rovar
# Output:
jojagog aror enon dodaemomonon
```