var foo= function(){
    this.bar = 11;
    this.fun = function(){
         alert(1);
    }
}
foo.a();
//Uncaught TypeError: undefined is not a function  
//bug new chrome v43.0.2342.2 canary (64-bit)  show 
//Uncaught TypeError:  foo.a is not a function  
yes all right!
