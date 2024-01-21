# Getting Started

Install Micropython stubs:

```
pip3 install -U micropython-rp2-pico-w-stubs --target ./typings --no-user
```

Install Pimoroni Pico stubs:

```
pushd ..
git clone https://github.com/pimoroni/pimoroni-pico-stubs.git
popd
pushd typings
ln -s ../../pimoroni-pico-stubs/* . 
popd
```