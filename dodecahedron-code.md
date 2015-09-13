function setup() {
  createCanvas(800,800);
}

function draw() {
  background(184,252,190);
  
  fill(139,220,247);//blue
  triangle(215,49,347,122,274,195);
  
  fill(212,244,250);//ltblue
  triangle(215,49,274,195,188,213);
  
  fill(139,220,247);//blue
  triangle(274,195,309,286,27,245);
  
  fill(235,181,234);//pink
  triangle(27,245,309,286,232,444);
  
  fill(154,86,179);//purp
  triangle(27,245,232,444,148,451);
  
  fill(212,244,250);//ltblue
  triangle(101,371,148,451,11,462);
  
  fill(154,86,179);//purp
  triangle(11,462,148,451,134,531);
  
  fill(212,244,250);//ltblue
  triangle(148,451,232,444,107,701);
 
  fill(235,181,234);//pink
  triangle(232,444,359,568,107,701);
  
  fill(69,69,69);//grey
  triangle(359,568,353,651,107,701);
 
  fill(154,86,179);//purp
  triangle(275,667,353,651,342,784);
  
  fill(69,69,69);//grey
  triangle(353,651,431,695,342,784);
  
  fill(154,86,179);//purp
  triangle(359,568,564,768,353,651);
  
  fill(235,181,234);//pink
  triangle(359,568,516,486,564,768);
  
  fill(132,176,250);//dkblue
  triangle(516,486,605,519,564,768);
  
  //middle hex
  
  fill(212,244,250);//ltblue
  triangle(309,286,232,444,369,434);
  
  fill(154,86,179);//purp
  triangle(232,444,369,434,359,568);
  
  fill(69,69,69);//grey
  triangle(369,434,516,486,359,568);
  
  fill(132,176,250);//dkblue
  triangle(369,434,516,486,485,313);
  
  fill(139,220,247);//blue
  triangle(309,286,485,313,369,434);
  
  //end hex
  
  fill(69,69,69);//grey
  triangle(605,519,752,571,591,603);
  
  fill(132,176,250);//dkblue
  triangle(678,445,752,571,605,519);
  
  fill(69,69,69);//grey
  triangle(516,486,605,519,768,354);
  
  fill(235,181,234);//pink
  triangle(485,313,768,354,516,486);
  
  fill(139,220,247);//blue
  triangle(557,237,768,354,485,313);
  
  fill(132,176,250);//dkblue
  triangle(557,237,672,115,644,285);
  
  fill(139,220,247);//blue
  triangle(505,148,672,115,557,237);
  
  fill(132,176,250);//dkblue
  triangle(485,313,557,237,436,31);
  
  fill(235,181,234);//pink
  triangle(485,313,436,31,309,286);
  
  fill(212,244,250);//ltblue
  triangle(309,286,274,195,436,31)
  
  fill(249,252,184);
  
  ellipse(156,182,20,20);
  
  ellipse(344,80,20,20);
  
  ellipse(522,114,20,20);
  
  ellipse(676,267,20,20);
  
  ellipse(714,451,20,20);
  
  ellipse(622,636,20,20);
  
  ellipse(436,744,20,20);
  
  ellipse(253,716,20,20);
  
  ellipse(94,554,20,20);
  
  ellipse(58,368,20,20);
  
  line(mouseX, mouseY, pmouseX, pmouseY);
  print(pmouseX + " -> " + mouseX);
  
}
