<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Toggle Opacity</title>
    <style>
        .hidden{
            display:none;
            transition: opacity 0.5s ease; /* Agrega una transición suave para la opacidad */
        }
    </style>
    <script src="https://code.jquery.com/jquery-3.6.4.min.js"></script>
</head>
<body>
<script>
    // Agrega un listener de clic al elemento disparador usando jQuery
    $('.news').click(function() {
        // Actualiza la opacidad del elemento oculto
        $('.hidden').css('display', 'block');
    });
</script>

</body>
</html>