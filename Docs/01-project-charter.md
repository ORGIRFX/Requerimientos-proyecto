\documentclass[12pt,letterpaper]{article}
\usepackage[spanish,es-nodecimaldot]{babel}
\usepackage[utf8]{inputenc}
\usepackage[T1]{fontenc}
\usepackage{lmodern}
\usepackage{graphicx}
\usepackage{amssymb}
\usepackage{enumitem}
\usepackage[letterpaper,margin=2.5cm]{geometry}
\usepackage{microtype}
\setlength{\parindent}{0pt}
\setlength{\parskip}{0.75em}
\setlist[itemize]{leftmargin=1.8em,itemsep=0.45em,topsep=0.4em}
\newcommand{\checkitem}{\item[\checkmark]}
\newcommand{\arrowitem}{\item[$\blacktriangleright$]}
\begin{document}
\begin{center}\Large\bfseries Estructura Inicial del Project Charter\end{center}
\vspace{0.5em}
\section*{1.\quad Identificación:}
\begin{minipage}[t]{0.63\textwidth}
\textbf{Nombre del Proyecto:} JME QR

\textbf{Equipo:}
\begin{itemize}[label=\checkmark]
\item Viteri Mateo - (Product Owner)
\item Manobanda Alexander - (Scrum Máster)
\item Cueva Erick - (Desarrollador Front-end)
\item Manobanda Jeanpierre - (Desarrollador Back-end)
\item Guaman Alexis - (QA/Tester)
\item Pacari Tupak - (Diseñador UX/UI)
\end{itemize}
\textbf{Fecha:} Miércoles 06 de Octubre del 2026

\textbf{Versión:} 0.01
\end{minipage}\hfill
\begin{minipage}[t]{0.32\textwidth}\vspace{1.5cm}\centering\includegraphics[width=\linewidth]{logotipo-jme-qr.png}\end{minipage}

\section*{2.\quad Contexto:}
\subsection*{2.1 Situación actual}
En muchos restaurantes, los clientes todavía dependen de menús físicos, deben esperar a que un mesero tome su pedido y, posteriormente, solicitar la cuenta para realizar el pago. Este proceso puede generar tiempos de espera, errores al registrar pedidos y dificultades para actualizar los precios o productos del menú.

Actualmente, los restaurantes buscan incorporar herramientas digitales que permitan agilizar la atención y ofrecer una experiencia más cómoda al cliente. El uso de dispositivos móviles y códigos QR permite acceder a la información sin depender exclusivamente del menú físico o de la atención directa del mesero.

\subsection*{2.2 Problema}
Cuando el proceso depende completamente del personal, especialmente en horas de alta demanda, pueden producirse confusiones, pedidos incompletos o tiempos de espera elevados. También puede resultar complicado mantener actualizada la información del menú de manera rápida.
\newpage
La gestión tradicional de pedidos puede provocar demoras en la atención, errores de comunicación entre el cliente y el personal, pérdida de tiempo al tomar y transmitir los pedidos y poca flexibilidad para consultar o actualizar el menú. Además, el proceso de pago normalmente requiere una interacción adicional con el personal del restaurante.

\subsection*{2.3 Necesidad}
Se necesita una solución digital o una optimización del sistema de pedidos que permita al cliente acceder al menú desde su teléfono mediante un código QR, seleccionar los productos que desea, personalizar su pedido, enviarlo a la cocina y realizar el pago de una manera sencilla y organizada directo a caja, para que de esta manera se pueda evitar saturaciones y confusiones.

\section*{3.\quad Dirección}
\subsection*{3.1 Propósito}
El propósito es desarrollar un sistema digital para restaurantes que permita gestionar el menú, los pedidos y los pagos mediante códigos QR, facilitando la interacción entre los clientes y el establecimiento y reduciendo el tiempo necesario para realizar un pedido, en pocas palabras se habla de una optimización al restaurante de manera digital

\subsection*{3.2 Objetivos}
\textbf{Objetivo general:}

Implementar un sistema de pedidos para restaurantes basado en códigos QR que permita consultar el menú, personalizar productos, enviar pedidos y realizar pagos desde un dispositivo móvil.

\textbf{Objetivos específicos:}
\begin{itemize}[label=$\blacktriangleright$]
\item Desarrollar un sistema mediante códigos QR que permita a los clientes consultar el menú, seleccionar y personalizar sus productos, realizar pedidos y efectuar el pago de manera rápida y sencilla.
\end{itemize}
\newpage
\begin{itemize}[label=$\blacktriangleright$]
\item Mejorar la gestión y atención del restaurante mediante la digitalización de los pedidos, facilitando al personal el control de las órdenes, la actualización del menú y el seguimiento de las ventas.
\item Permitir seleccionar cantidades y personalizar los productos además de mostrar productos, precios, fotografías y descripciones.
\end{itemize}

\subsection*{3.3 Solución propuesta}
Se propone desarrollar un sistema digital de pedidos para restaurantes mediante códigos QR, que permita a los clientes acceder al menú directamente desde su teléfono celular sin necesidad de utilizar un menú físico. El sistema mostrará los productos disponibles, sus precios, imágenes y descripciones, permitiendo que cada cliente pueda seleccionar y personalizar su pedido según sus preferencias.

Además, la propuesta busca mejorar la gestión interna del restaurante, permitiendo que los pedidos realizados por los clientes sean recibidos y organizados digitalmente por el personal. El sistema también incorporará una opción de pago, con el objetivo de facilitar el proceso de compra y brindar un servicio más rápido, organizado y cómodo tanto para el cliente como para el restaurante.

\section*{4. Contexto organizacional}
\subsection*{4.1 Stakeholders}
\begin{itemize}[label=\checkmark]
\item Cueva Erick
\item Ing. Alex Mora
\end{itemize}
\subsection*{4.2 Usuarios}
Cliente: el que consulta el menú, selecciona productos, realiza pedidos y pagos.

Administrador: el que administra productos, precios, mesas, pedidos y reportes.

Personal de cocina: el visualiza y actualiza el estado de los pedidos.

Personal de atención: ellos supervisan pedidos y apoyan al cliente cuando sea necesario.
\newpage
\subsection*{4.3 Beneficios}
Reduce el tiempo necesario para tomar pedidos.

Disminuye errores al registrar los productos solicitados.

Permite actualizar el menú y los precios de forma centralizada.

Facilita la personalización de los pedidos.

Mejora la experiencia del cliente.

Permite consultar el estado de los pedidos.

Facilita el proceso de pago.

Reduce el uso de menús físicos.

Permite al restaurante obtener información organizada sobre sus pedidos y ventas.
\end{document}
