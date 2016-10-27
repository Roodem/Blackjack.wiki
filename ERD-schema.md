## ERD schema: versie 1.0

![erd schema](http://i.imgur.com/cpKEmMu.png)

##SQL
```
CREATE TABLE Game (gameId int(10) NOT NULL AUTO_INCREMENT, `date` date NOT NULL, aantspelers int(10) NOT NULL, PRIMARY KEY (gameId));
CREATE TABLE Kaart (kaartnaam varchar(255) NOT NULL, kaarturl varchar(255) NOT NULL, PRIMARY KEY (kaartnaam));
CREATE TABLE Player (icoonId varchar(30) NOT NULL, nickname varchar(255) NOT NULL, balance int(10) NOT NULL, Adminmail varchar(50) NOT NULL, PRIMARY KEY (nickname));
CREATE TABLE Player_Game (GamegameId int(10) NOT NULL, Playernickname varchar(255) NOT NULL, winst int(10), PRIMARY KEY (GamegameId, Playernickname));
ALTER TABLE Player ADD INDEX FKPlayer138316 (Adminmail), ADD CONSTRAINT FKPlayer138316 FOREIGN KEY (Adminmail) REFERENCES Admin (mail);
ALTER TABLE Player ADD INDEX FKPlayer729389 (icoonId), ADD CONSTRAINT FKPlayer729389 FOREIGN KEY (icoonId) REFERENCES Icoon (icoonnaam);
ALTER TABLE Player_Game ADD INDEX FKPlayer_Gam338960 (Playernickname), ADD CONSTRAINT FKPlayer_Gam338960 FOREIGN KEY (Playernickname) REFERENCES Player (nickname);
ALTER TABLE Player_Game ADD INDEX FKPlayer_Gam270724 (GamegameId), ADD CONSTRAINT FKPlayer_Gam270724 FOREIGN KEY (GamegameId) REFERENCES Game (gameId);

```

