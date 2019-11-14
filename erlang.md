https://hostpresto.com/community/tutorials/how-to-install-erlang-on-ubuntu-16-04/

## install

```bash
wget https://packages.erlang-solutions.com/erlang-solutions_1.0_all.deb
sudo dpkg -i erlang-solutions_1.0_all.deb

sudo apt-get install erlang
```

## version

`erl -eval 'erlang:display(erlang:system_info(otp_release)), halt().'  -noshell`