### # **Problem 1:** 
**SSH Connection Failure - public key permission denied**

**Solution :** 
 
    * sudo raspi-config -> under ssh -> enable -> ok -> finish
    * sudo nano /etc/ssh/sshd_config -> PasswordAuthentication yes -> save
### # **Problem 2:** 
**Asterisk install step configure - termcap support not found (on modern systems, this typically means the ncurses development package is missing)**
**Solution :** 
   * sudo apt-get install libncurses5-dev libncursesw5-dev
### # **Problem 3:** 
**Asterisk install step configure - uuid support not found (this typically means the uuid development package is missing)**
**Solution :** 
   *  sudo apt-get install uuid-dev 

### # **Problem 4:** 
**JSON support not found (this typically means the libjansson development package is missing)**
**Solution :** 
   *  sudo apt-get install libjansson-dev 

### # **Problem 5:** 
**sudo apt-get install libxml2-dev install step**

E: Unable to fetch some archives, maybe run apt-get update or try with --fix-missing?

**Solution :** 
   *   sudo apt-get update --fix-missing
### # **Problem 6:**
 
**configure: error: *** Asterisk now uses SQLite3 for the internal Asterisk database. **
 
**Solution :** 
   *   sudo apt-get install libsqlite3-dev



