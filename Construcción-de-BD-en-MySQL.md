-- phpMyAdmin SQL Dump
-- version 5.0.2
-- https://www.phpmyadmin.net/
--
-- Servidor: 127.0.0.1
-- Tiempo de generaciÃ³n: 26-11-2020 a las 05:56:59
-- VersiÃ³n del servidor: 10.4.14-MariaDB
-- VersiÃ³n de PHP: 7.4.9

SET SQL_MODE = "NO_AUTO_VALUE_ON_ZERO";
START TRANSACTION;
SET time_zone = "+00:00";


/*!40101 SET @OLD_CHARACTER_SET_CLIENT=@@CHARACTER_SET_CLIENT */;
/*!40101 SET @OLD_CHARACTER_SET_RESULTS=@@CHARACTER_SET_RESULTS */;
/*!40101 SET @OLD_COLLATION_CONNECTION=@@COLLATION_CONNECTION */;
/*!40101 SET NAMES utf8mb4 */;

--
-- Base de datos: `bd_rohstoffe`
--

-- --------------------------------------------------------

--
-- Estructura de tabla para la tabla `productos`
--

CREATE TABLE `productos` (
  `id_producto` mediumint(8) UNSIGNED NOT NULL,
  `nombre_producto` varchar(255) DEFAULT NULL,
  `stock` mediumint(9) DEFAULT NULL,
  `valor_unidad` mediumint(9) DEFAULT NULL,
  `imagen_producto` varchar(255) DEFAULT NULL,
  `nombre_empresa` varchar(255) DEFAULT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

--
-- Volcado de datos para la tabla `productos`
--

INSERT INTO `productos` (`id_producto`, `nombre_producto`, `stock`, `valor_unidad`, `imagen_producto`, `nombre_empresa`) VALUES
(1, 'Kermit', 85, 28070, '10741', 'Risus Duis A Limited'),
(2, 'Unity', 36, 20884, '04139', 'Ac Sem Limited'),
(3, 'Dahlia', 84, 22702, '56921', 'Lobortis Mauris Suspendisse Corporation'),
(4, 'Graham', 67, 23474, '88476', 'Vitae Velit Company'),
(5, 'Tatyana', 27, 24760, '33255', 'Mauris Erat Eget PC'),
(6, 'Jerome', 35, 22589, '16437', 'In Mi Industries'),
(7, 'Maggy', 78, 20349, '97694', 'Augue Company'),
(8, 'Isabella', 60, 23669, '16805', 'Sed Nulla Ante PC'),
(9, 'Quentin', 28, 21931, '87659', 'Tincidunt LLC'),
(10, 'Ivor', 94, 26966, '14533', 'Imperdiet Institute');

--
-- Ãndices para tablas volcadas
--

--
-- Indices de la tabla `productos`
--
ALTER TABLE `productos`
  ADD PRIMARY KEY (`id_producto`);

--
-- AUTO_INCREMENT de las tablas volcadas
--
-- AUTO_INCREMENT de la tabla `productos`
--
ALTER TABLE `productos`
  MODIFY `id_producto` mediumint(8) UNSIGNED NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=11;
COMMIT;

/*!40101 SET CHARACTER_SET_CLIENT=@OLD_CHARACTER_SET_CLIENT */;
/*!40101 SET CHARACTER_SET_RESULTS=@OLD_CHARACTER_SET_RESULTS */;
/*!40101 SET COLLATION_CONNECTION=@OLD_COLLATION_CONNECTION */;
