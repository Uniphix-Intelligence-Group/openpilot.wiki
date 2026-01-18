Crack Notes


# Setup

```bash
cd openpilot
tools/op.sh setup
source .venv/bin/activate
scons -u -j$(nproc)
```

# Run CTF Debug UI
Terminal 1: # Debug UI
```bash
./tools/replay/ui.py
```

Terminal 2: route replay
```bash
cd tools/replay
./replay '0c7f0c7f0c7f0c7f|2021-10-13--13-00-00' --dcam --ecam
```