Welcome to the SDP2 wiki!
# 

<html>
 <head>    
 <title> var fashions </title>
<meta name="viewport" content="width=device-width, initial-scale=1">
                                   <style type="text/css">
                                        .mySlides {
                                        margin-left: 900px;

                                                    }
.text{
                                          color: red;
                                            font-size: 50px;
                                               font-family: papyrus;
                                              padding: 8px 12px;
                                               position: absolute;
                                                  bottom: 350px;
                                                  width: 100%;
                                                text-align: left;
                                                text-shadow: 5px 5px 5px yellow;
}

                                           body{
                                                          background-image:url("C:\Users\VYSHNAVI\OneDrive\Desktop\sdp2.png");
                                                                   background-repeat: no-repeat;
                                                                    background-attatchment: fixed;
                                                                    background-color:white;
                                                          background-size: 100% 100%
                                                    }
                                                     .h1 {
                                                         text-shadow: 0 0 3px #FF0000, 0 0 5px #0000FF;
                                                         text-align: center;
                                                         font-family: san-serif;
                                                    }
                                     .h2 {
                                                         text-shadow: black;
                                                         text-align: left;
                                                         
                                                    }
                                     .h3 {
                                                         text-shadow: black;
                                                         text-align: left;
                                                         
                                                    }

                                            ul {
                                               list-style-type: none;
                                              margin: 0;
                                             padding: 0;
                                            width: 200px;
                                           background-color: lightblue;
                                               }
                                   ul.1 {
                                               list-style-type: none;
                                              margin: 0;
                                             padding: 0;
                                            width: 200px;
                                           background-color: none;
                                               }
                                    ul.2 {
                                               list-style-type: none;
                                              margin: 0;
                                             padding: 100;
                                            width: 200px;
                                           background-color: none;
                                               }

                             li a {
                                    display: block;
                                    color: darkblue;
                                   padding: 8px 16px;
                                 text-decoration: none;
                                }

                       

                    li a.active {
                  background-color: white;
                  color: black;
                    }
               li a:hover:not(.active) {
             background-color: white;
             color: red;
}

                                   </style>
                   </head>
                   <body>
<marquee behavior="scroll" direction="right">Dream it make it......</marquee>
              <h1 class="h1"> VAR Fashions</h1>
             



<ul>
  <li><a href="logi.html">LOGIN</a></li>
  <li><a href="reg.html">REGISTER</a></li>
  <li><a href="airgo_about.html">ABOUT</a></li>
  <li><a href="airgo_contact.html">CONTACT</a></li>
 
 
</ul>



                     
<div style="max-width:400px">
  <div class="mySlides">
     <img src="C:\Users\VYSHNAVI\OneDrive\Desktop\plll.jpg" style="width:500px" >
     
  </div>
  <div class="mySlides">
     <img src="C:\Users\VYSHNAVI\OneDrive\Desktop\fash.jpg" style="width:500px" >
     
  </div>
  <div class="mySlides">
     <img src="C:\Users\VYSHNAVI\OneDrive\Desktop\sen.jpg" style="width:500px" >
     
  </div>
   
</div>

<script>
var slideIndex = 0;
carousel();

function carousel() {
  var i;
  var x = document.getElementsByClassName("mySlides");
  for (i = 0; i < x.length; i++) {
    x[i].style.display = "none";
  }
  slideIndex++;
  if (slideIndex > x.length) {slideIndex = 1}
  x[slideIndex-1].style.display = "block";
  setTimeout(carousel, 2000);
}
</script>


                                 
                   </body>
</html>