-- phpMyAdmin SQL Dump
-- version 5.0.2
-- https://www.phpmyadmin.net/
--
-- Servidor: 127.0.0.1
-- Tiempo de generaciÃ³n: 13-10-2020 a las 20:31:26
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
-- Estructura de tabla para la tabla `administrador`
--

CREATE TABLE `administrador` (
  `Nombre` text NOT NULL,
  `Apellido` text NOT NULL,
  `Correo` varchar(100) NOT NULL,
  `ContraseÃ±a` varchar(100) NOT NULL,
  `Id_admin` int(5) NOT NULL COMMENT 'el id_admin pasa a ser clave secundaria en productos y en perfumerÃ­a',
  `id_perfumerÃ­a` int(5) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- --------------------------------------------------------

--
-- Estructura de tabla para la tabla `carrito de compra`
--

CREATE TABLE `carrito de compra` (
  `Id_perfumerÃ­a` int(5) NOT NULL,
  `Id_producto` int(5) NOT NULL,
  `Id_compra` int(5) NOT NULL,
  `Cantidad` int(100) NOT NULL,
  `Valor total` int(9) NOT NULL,
  `Valor unidad` int(9) NOT NULL,
  `Subtotal` int(9) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

--
-- Volcado de datos para la tabla `carrito de compra`
--

INSERT INTO `carrito de compra` (`Id_perfumerÃ­a`, `Id_producto`, `Id_compra`, `Cantidad`, `Valor total`, `Valor unidad`, `Subtotal`) VALUES
(3, 5, 3, 4, 10, 5, 2);

-- --------------------------------------------------------

--
-- Estructura de tabla para la tabla `comprador`
--

CREATE TABLE `comprador` (
  `Nombre` text NOT NULL,
  `Apellido` text NOT NULL,
  `Correo` varchar(100) NOT NULL,
  `ContraseÃ±a` varchar(100) NOT NULL,
  `Id_usuario` int(5) NOT NULL COMMENT 'id_usuario es clave secundaria en productos y en carrito de compra y favoritos'
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- --------------------------------------------------------

--
-- Estructura de tabla para la tabla `favoritos`
--

CREATE TABLE `favoritos` (
  `Id_favoritos` int(5) NOT NULL,
  `Id_producto` int(5) NOT NULL,
  `Id_perfumerÃ­a` int(5) NOT NULL,
  `Valor unidad` int(9) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- --------------------------------------------------------

--
-- Estructura de tabla para la tabla `historial de pedidos`
--

CREATE TABLE `historial de pedidos` (
  `Id_compra` int(5) NOT NULL,
  `Fecha` date NOT NULL,
  `Id_perfumerÃ­a` int(5) NOT NULL,
  `Cantidad` int(100) NOT NULL,
  `Id_pedido` int(5) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

--
-- Volcado de datos para la tabla `historial de pedidos`
--

INSERT INTO `historial de pedidos` (`Id_compra`, `Fecha`, `Id_perfumerÃ­a`, `Cantidad`, `Id_pedido`) VALUES
(4, '0000-00-00', 4, 40, 43);

-- --------------------------------------------------------

--
-- Estructura de tabla para la tabla `perfumerÃ­a`
--

CREATE TABLE `perfumerÃ­a` (
  `Nombre` text NOT NULL,
  `Contacto` int(8) NOT NULL,
  `DirecciÃ³n` varchar(100) NOT NULL,
  `Id_productos` int(5) NOT NULL,
  `Id_admin` int(5) NOT NULL,
  `Id_perfumerÃ­a` int(5) NOT NULL COMMENT 'id_perfumerÃ­a es clave secundaria en productos y en administrador'
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- --------------------------------------------------------

--
-- Estructura de tabla para la tabla `productos`
--

CREATE TABLE `productos` (
  `Id_producto` int(5) NOT NULL,
  `Id_perfumerÃ­a` int(5) NOT NULL,
  `Nombre` text NOT NULL,
  `Precio` int(100) NOT NULL,
  `PuntuaciÃ³n` int(5) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

--
-- Ãndices para tablas volcadas
--

--
-- Indices de la tabla `administrador`
--
ALTER TABLE `administrador`
  ADD PRIMARY KEY (`Id_admin`);

--
-- Indices de la tabla `carrito de compra`
--
ALTER TABLE `carrito de compra`
  ADD PRIMARY KEY (`Id_compra`);

--
-- Indices de la tabla `comprador`
--
ALTER TABLE `comprador`
  ADD PRIMARY KEY (`Id_usuario`);

--
-- Indices de la tabla `favoritos`
--
ALTER TABLE `favoritos`
  ADD PRIMARY KEY (`Id_favoritos`);

--
-- Indices de la tabla `historial de pedidos`
--
ALTER TABLE `historial de pedidos`
  ADD PRIMARY KEY (`Id_pedido`);

--
-- Indices de la tabla `perfumerÃ­a`
--
ALTER TABLE `perfumerÃ­a`
  ADD PRIMARY KEY (`Id_perfumerÃ­a`);

--
-- Indices de la tabla `productos`
--
ALTER TABLE `productos`
  ADD PRIMARY KEY (`Id_producto`);
COMMIT;

/*!40101 SET CHARACTER_SET_CLIENT=@OLD_CHARACTER_SET_CLIENT */;
/*!40101 SET CHARACTER_SET_RESULTS=@OLD_CHARACTER_SET_RESULTS */;
/*!40101 SET COLLATION_CONNECTION=@OLD_COLLATION_CONNECTION */;
