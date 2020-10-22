-- phpMyAdmin SQL Dump
-- version 5.0.2
-- https://www.phpmyadmin.net/
--
-- Servidor: 127.0.0.1
-- Tiempo de generaciÃ³n: 23-10-2020 a las 01:13:44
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
-- Estructura de tabla para la tabla `carrito_de_compra`
--

CREATE TABLE `carrito_de_compra` (
  `id_carrito` mediumint(8) UNSIGNED NOT NULL,
  `cantidad` mediumint(9) DEFAULT NULL,
  `valor_total` mediumint(9) DEFAULT NULL,
  `direccion_entrega` varchar(255) DEFAULT NULL,
  `monto` mediumint(9) DEFAULT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

--
-- Volcado de datos para la tabla `carrito_de_compra`
--

INSERT INTO `carrito_de_compra` (`id_carrito`, `cantidad`, `valor_total`, `direccion_entrega`, `monto`) VALUES
(1, 2, 197995, '05246', 146792),
(2, 1, 53605, '01953', 199481),
(3, 8, 160160, '65073', 72383),
(4, 2, 162891, '98267', 55644),
(5, 9, 30223, '01513', 49643),
(6, 5, 90862, '03306', 85850),
(7, 4, 61372, '32006', 133355),
(8, 5, 87383, '50621', 40800),
(9, 6, 147394, '89556', 40720),
(10, 8, 170801, '74883', 100054);

-- --------------------------------------------------------

--
-- Estructura de tabla para la tabla `compradores`
--

CREATE TABLE `compradores` (
  `id_comprador` mediumint(8) UNSIGNED NOT NULL,
  `nombre_completo` varchar(255) DEFAULT NULL,
  `correo` varchar(255) DEFAULT NULL,
  `contrasena` varchar(255) DEFAULT NULL,
  `id_carrito` mediumint(8) UNSIGNED NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

--
-- Volcado de datos para la tabla `compradores`
--

INSERT INTO `compradores` (`id_comprador`, `nombre_completo`, `correo`, `contrasena`, `id_carrito`) VALUES
(1, 'Dustin Hatfield', 'pede.Cum.sociis@volutpat.org', 'GHH16YIE8ZC', 0),
(2, 'Russell Murray', 'at@consectetuer.com', 'YHK22RTM6IX', 0),
(3, 'Cedric Mccoy', 'Nam@lobortisClass.ca', 'OIB24OZK4NO', 0),
(4, 'Lucas Mcfarland', 'lorem.lorem.luctus@ametorci.org', 'LJR57JBW8BL', 0),
(5, 'Demetrius Roach', 'cursus.luctus.ipsum@Aeneaneget.com', 'QMP36NZE0XV', 0),
(6, 'Lester Ray', 'erat@arcuAliquam.ca', 'TGG32WZD1KK', 0),
(7, 'Derek Mooney', 'faucibus@aaliquetvel.ca', 'XPP31SOZ1VT', 0),
(8, 'Solomon Byrd', 'dignissim.Maecenas@urna.org', 'MVR00RYF8XY', 0),
(9, 'Nathaniel Leonard', 'blandit@Inmipede.ca', 'JBE90ODX7VI', 0),
(10, 'Linus Alvarez', 'sodales.elit.erat@faucibusMorbivehicula.net', 'PLQ29XZB6BN', 0);

-- --------------------------------------------------------

--
-- Estructura de tabla para la tabla `empresas`
--

CREATE TABLE `empresas` (
  `id_empresa` mediumint(8) UNSIGNED NOT NULL,
  `nombre_empresa` varchar(255) DEFAULT NULL,
  `nombre_propetario` varchar(255) DEFAULT NULL,
  `correo_empresa` varchar(255) DEFAULT NULL,
  `contrasena_empresa` varchar(255) DEFAULT NULL,
  `direccion` varchar(255) DEFAULT NULL,
  `telefono` varchar(100) DEFAULT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

--
-- Volcado de datos para la tabla `empresas`
--

INSERT INTO `empresas` (`id_empresa`, `nombre_empresa`, `nombre_propetario`, `correo_empresa`, `contrasena_empresa`, `direccion`, `telefono`) VALUES
(1, 'Egestas Limited', 'Kenyon Barker', 'morbi.tristique.senectus@euenimEtiam.edu', 'PCB74JKX6JU', '156-8605 Nulla Calle', '(710) 200-1834'),
(2, 'Aliquam Erat LLP', 'Solomon Zamora', 'aliquam.iaculis.lacus@aliquetProin.edu', 'NUA59NGG4PV', 'Apartado nÃºm.: 550, 5646 Dictum C/', '(921) 487-1058'),
(3, 'Ipsum Corporation', 'Todd Burt', 'sem.vitae@venenatis.co.uk', 'KMW56BTG0ZL', '498 Et, Av.', '(392) 640-7166'),
(4, 'Sit Limited', 'Damian Tate', 'eget.volutpat.ornare@inaliquet.edu', 'SKA72WYB0GC', '824-552 Arcu Avenida', '(403) 419-1785'),
(5, 'Sodales Nisi Magna Ltd', 'Cade Carter', 'posuere.cubilia@NulladignissimMaecenas.com', 'UFU87JSR3IL', 'Apartado nÃºm.: 349, 9792 Vitae Avenida', '(730) 474-0676'),
(6, 'Ac Company', 'Dorian Burch', 'aptent.taciti.sociosqu@metus.org', 'NVH27VFA2SG', 'Apartado nÃºm.: 144, 7664 Ornare, Calle', '(174) 675-5279'),
(7, 'Ullamcorper Velit Consulting', 'Driscoll Delacruz', 'nibh.vulputate.mauris@orci.co.uk', 'XCD66ABF5MR', 'Apdo.:933-6764 Proin Ctra.', '(460) 923-8846'),
(8, 'Donec Porttitor Tellus Associates', 'Gage Fuentes', 'et@sedduiFusce.net', 'PIO16CWN7WH', 'Apartado nÃºm.: 448, 1721 Erat Avda.', '(938) 739-9517'),
(9, 'Ornare Corp.', 'Magee Lucas', 'erat.neque.non@Cumsociisnatoque.ca', 'YJV58DRV1CA', '4275 Amet, Calle', '(407) 104-5354'),
(10, 'Convallis LLC', 'Amal Collier', 'malesuada@Vivamussit.net', 'XPI60NVM3QT', '9635 Ornare, Carretera', '(928) 414-1158');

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
-- Indices de la tabla `carrito_de_compra`
--
ALTER TABLE `carrito_de_compra`
  ADD PRIMARY KEY (`id_carrito`);

--
-- Indices de la tabla `compradores`
--
ALTER TABLE `compradores`
  ADD PRIMARY KEY (`id_comprador`);

--
-- Indices de la tabla `empresas`
--
ALTER TABLE `empresas`
  ADD PRIMARY KEY (`id_empresa`);

--
-- Indices de la tabla `productos`
--
ALTER TABLE `productos`
  ADD PRIMARY KEY (`id_producto`);

--
-- AUTO_INCREMENT de las tablas volcadas
--

--
-- AUTO_INCREMENT de la tabla `carrito_de_compra`
--
ALTER TABLE `carrito_de_compra`
  MODIFY `id_carrito` mediumint(8) UNSIGNED NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=11;

--
-- AUTO_INCREMENT de la tabla `compradores`
--
ALTER TABLE `compradores`
  MODIFY `id_comprador` mediumint(8) UNSIGNED NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=11;

--
-- AUTO_INCREMENT de la tabla `empresas`
--
ALTER TABLE `empresas`
  MODIFY `id_empresa` mediumint(8) UNSIGNED NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=11;

--
-- AUTO_INCREMENT de la tabla `productos`
--
ALTER TABLE `productos`
  MODIFY `id_producto` mediumint(8) UNSIGNED NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=11;
COMMIT;

/*!40101 SET CHARACTER_SET_CLIENT=@OLD_CHARACTER_SET_CLIENT */;
/*!40101 SET CHARACTER_SET_RESULTS=@OLD_CHARACTER_SET_RESULTS */;
/*!40101 SET COLLATION_CONNECTION=@OLD_COLLATION_CONNECTION */;

