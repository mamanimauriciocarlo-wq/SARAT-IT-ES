[compilar.yml](https://github.com/user-attachments/files/36965141/compilar.yml)
name: Crear SARAH IT para Windows
on: workflow_dispatch
jobs:
  windows:
    runs-on: windows-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      - run: python -c "import zipfile; zipfile.ZipFile('sarah-it_windows_mac.zip').extractall('app')"
      - run: pip install mss pillow pynput cryptography pyinstaller
      - run: pyinstaller --noconfirm --onefile --windowed --name SARAH_IT --icon logo.ico --add-data "logo.png;." sarah_it.py
        working-directory: app
      - uses: actions/upload-artifact@v4
        with:
          name: SARAH_IT_Windows
          path: app/dist/SARAH_IT.exe
