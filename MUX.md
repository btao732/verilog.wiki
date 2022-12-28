There are multiple ways to describe a multiplexer.
##  use ? : as if-then
  > assign out = (sel == 2'b00) ? D0 : 
               ((sel == 2'b01) ? D1 : 
               ((sel == 2'b10) ? D2 : D3) );

##  use case statement
>  case (sel) 
      2'b00 : r = D0;
      2'b01 : r = D1;
      2'b10 : r = D2;
      2'b11 : r = D3;
      default : r = D0;
      endcase;
1. case must be in an always block
2. r is a register type 
3. assign out to be t 

