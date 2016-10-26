## ERD schema: versie 1.0

![erd schema](http://i.imgur.com/cpKEmMu.png)

##SQL
```
-- phpMyAdmin SQL Dump
-- version 4.5.1
-- http://www.phpmyadmin.net
--
-- Host: 127.0.0.1
-- Generation Time: Oct 26, 2016 at 08:12 PM
-- Server version: 10.1.16-MariaDB
-- PHP Version: 5.5.38

SET SQL_MODE = "NO_AUTO_VALUE_ON_ZERO";
SET time_zone = "+00:00";


/*!40101 SET @OLD_CHARACTER_SET_CLIENT=@@CHARACTER_SET_CLIENT */;
/*!40101 SET @OLD_CHARACTER_SET_RESULTS=@@CHARACTER_SET_RESULTS */;
/*!40101 SET @OLD_COLLATION_CONNECTION=@@COLLATION_CONNECTION */;
/*!40101 SET NAMES utf8mb4 */;

--
-- Database: `blackjack`
--

-- --------------------------------------------------------

--
-- Table structure for table `admin`
--

CREATE TABLE `admin` (
  `mail` varchar(50) NOT NULL,
  `name` varchar(255) NOT NULL,
  `paswoord` varchar(10) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=latin1;

-- --------------------------------------------------------

--
-- Table structure for table `game`
--

CREATE TABLE `game` (
  `gameId` int(10) NOT NULL,
  `date` date NOT NULL,
  `aantspelers` int(10) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=latin1;

-- --------------------------------------------------------

--
-- Table structure for table `icoon`
--

CREATE TABLE `icoon` (
  `icoonid` int(10) NOT NULL,
  `icoonurl` varchar(255) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=latin1;

-- --------------------------------------------------------

--
-- Table structure for table `kaart`
--

CREATE TABLE `kaart` (
  `kaartnaam` varchar(255) NOT NULL,
  `kaarturl` varchar(255) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=latin1;

-- --------------------------------------------------------

--
-- Table structure for table `player`
--

CREATE TABLE `player` (
  `icoonId` int(10) NOT NULL,
  `nickname` varchar(255) NOT NULL,
  `balance` int(10) NOT NULL,
  `playerid` int(10) NOT NULL,
  `Adminmail` varchar(50) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=latin1;

-- --------------------------------------------------------

--
-- Table structure for table `player_game`
--

CREATE TABLE `player_game` (
  `Playerplayerid` int(10) NOT NULL,
  `GamegameId` int(10) NOT NULL,
  `winst` int(10) DEFAULT NULL
) ENGINE=InnoDB DEFAULT CHARSET=latin1;

--
-- Indexes for dumped tables
--

--
-- Indexes for table `admin`
--
ALTER TABLE `admin`
  ADD PRIMARY KEY (`mail`);

--
-- Indexes for table `game`
--
ALTER TABLE `game`
  ADD PRIMARY KEY (`gameId`);

--
-- Indexes for table `icoon`
--
ALTER TABLE `icoon`
  ADD PRIMARY KEY (`icoonid`);

--
-- Indexes for table `kaart`
--
ALTER TABLE `kaart`
  ADD PRIMARY KEY (`kaartnaam`);

--
-- Indexes for table `player`
--
ALTER TABLE `player`
  ADD PRIMARY KEY (`playerid`),
  ADD KEY `FKPlayer138316` (`Adminmail`),
  ADD KEY `FKPlayer228601` (`icoonId`);

--
-- Indexes for table `player_game`
--
ALTER TABLE `player_game`
  ADD PRIMARY KEY (`Playerplayerid`,`GamegameId`),
  ADD KEY `FKPlayer_Gam462009` (`Playerplayerid`),
  ADD KEY `FKPlayer_Gam270724` (`GamegameId`);

--
-- AUTO_INCREMENT for dumped tables
--

--
-- AUTO_INCREMENT for table `game`
--
ALTER TABLE `game`
  MODIFY `gameId` int(10) NOT NULL AUTO_INCREMENT;
--
-- AUTO_INCREMENT for table `icoon`
--
ALTER TABLE `icoon`
  MODIFY `icoonid` int(10) NOT NULL AUTO_INCREMENT;
--
-- AUTO_INCREMENT for table `player`
--
ALTER TABLE `player`
  MODIFY `playerid` int(10) NOT NULL AUTO_INCREMENT;
--
-- Constraints for dumped tables
--

--
-- Constraints for table `player`
--
ALTER TABLE `player`
  ADD CONSTRAINT `FKPlayer138316` FOREIGN KEY (`Adminmail`) REFERENCES `admin` (`mail`),
  ADD CONSTRAINT `FKPlayer228601` FOREIGN KEY (`icoonId`) REFERENCES `icoon` (`icoonid`);

--
-- Constraints for table `player_game`
--
ALTER TABLE `player_game`
  ADD CONSTRAINT `FKPlayer_Gam270724` FOREIGN KEY (`GamegameId`) REFERENCES `game` (`gameId`),
  ADD CONSTRAINT `FKPlayer_Gam462009` FOREIGN KEY (`Playerplayerid`) REFERENCES `player` (`playerid`);

/*!40101 SET CHARACTER_SET_CLIENT=@OLD_CHARACTER_SET_CLIENT */;
/*!40101 SET CHARACTER_SET_RESULTS=@OLD_CHARACTER_SET_RESULTS */;
/*!40101 SET COLLATION_CONNECTION=@OLD_COLLATION_CONNECTION */;
```

