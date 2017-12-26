Problem 1:
-----------

Solution :
--------

SSH Connection Failure - public key permission denied
------------------------------------------------------
  > sudo raspi-config -> under ssh -> enable -> ok -> finish
  > sudo nano /etc/ssh/sshd_config -> PasswordAuthentication yes -> save