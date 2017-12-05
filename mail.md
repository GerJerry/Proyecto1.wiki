<?php
    $from="psicoterapiaviajeinterior@gmail.com";
    $name=$_POST["name"];
    $email=$_POST["email"];
    $phone=$_POST["phone"];
    $subject=$_POST["subject"];
    $comments=$_POST["comments"];
    $content=$_POST["name:".$name."\nemail:".$email."\nphone:" .$phone."\nsubject:".$subject."\ncomments:".$comments
    mail($from,"functions",$content);
    
    echo "Gracias por contactarnos! Estaremos en contacto en menos de 48 hrs."
    ?>