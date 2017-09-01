Welcome to the artificial-intelligence-php-mysql wiki!
Get the ai.sql dump here https://pastebin.com/fKNfPf3K
Or below...

-- phpMyAdmin SQL Dump
-- version 5.0.0
-- http://www.phpmyadmin.net
--
-- Host: localhost
-- Generation Time: Sep 01, 2017 at 07:05 AM
-- Server version: 5.1.46
-- PHP Version: 5.3.2

SET SQL_MODE="NO_AUTO_VALUE_ON_ZERO";


/*!40101 SET @OLD_CHARACTER_SET_CLIENT=@@CHARACTER_SET_CLIENT */;
/*!40101 SET @OLD_CHARACTER_SET_RESULTS=@@CHARACTER_SET_RESULTS */;
/*!40101 SET @OLD_COLLATION_CONNECTION=@@COLLATION_CONNECTION */;
/*!40101 SET NAMES utf8 */;

--
-- Database: `ai`
--

-- --------------------------------------------------------

--
-- Table structure for table `id`
--

CREATE TABLE IF NOT EXISTS `id` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `feelings` varchar(300) COLLATE latin1_general_ci NOT NULL,
  `mood` varchar(300) COLLATE latin1_general_ci NOT NULL,
  `MoodType` varchar(300) COLLATE latin1_general_ci NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=MyISAM  DEFAULT CHARSET=latin1 COLLATE=latin1_general_ci AUTO_INCREMENT=3 ;

--
-- Dumping data for table `id`
--

INSERT INTO `id` (`id`, `feelings`, `mood`, `MoodType`) VALUES
(1, 'hello', 'gdk', 'yes'),
(2, 'gdk', 'ok', 'good');

