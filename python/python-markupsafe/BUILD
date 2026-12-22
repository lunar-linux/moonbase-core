export PYTHONDONTWRITEBYTECODE=1 PYTHONNOUSERSITE=1 &&
export PIP_CONFIG_FILE=/dev/null PIP_DISABLE_PIP_VERSION_CHECK=1 &&

work=$(mktemp -d "$PWD/.markupsafe-build.XXXXXX") &&

python3 -m venv --system-site-packages "$work/venv" &&

"$work/venv/bin/python" -m pip install \
  --no-index --no-deps --no-build-isolation \
  --ignore-installed --no-cache-dir --no-compile \
  --root="$work/stage" --prefix=/usr . &&

python3 -m compileall -q -f -o 0 -o 1 \
  -s "$work/stage" -p / "$work/stage/usr" &&

prepare_install &&

install_destdir "$work/stage"
