// Slideshow
let images = [
    "images/image1.jpeg",
    "images/image2.jpeg",
    "images/image3.jpeg"
];

let i = 0;

setInterval(() => {
    i = (i + 1) % images.length;
    document.getElementById("slide").src = images[i];
}, 3000);

// jQuery effects
$(document).ready(function () {

    $(".toggle").click(function () {
        $(this).prev(".more").slideToggle();
    });

    $("#regForm").submit(function (e) {
        e.preventDefault();

        if ($("#adm").val() && $("#name").val() && $("#email").val()) {
            $("#success").fadeIn();
            this.reset();
        }
    });

});