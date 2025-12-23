.model small
.stack 100h
.data
NUM DB "Enter the Number=$"
MSG1 DB 13,10,"This Number is Even$"
   MSG2 DB 13,10,"This Number is ODD$"
   .CODE
   main proc
    MOV AX,@DATA
    MOV DS,AX
    
    LEA DX,NUM
    MOV AH,09H
    INT 21H  
    
    MOV AH,01H
    INT 21H    
    
    MOV AH,0
    MOV BL,2
    DIV BL
    
    CMP AH,0
    JE EVEN
    JNE ODD
    
    EVEN:
    LEA DX,MSG1
    MOV AH,09H
    INT 21H
    
    JMP EXIT 
    
    
     ODD:
    LEA DX,MSG2
    MOV AH,09H
    INT 21H
               
    EXIT:
    MOV AH,04CH
    INT 21H           
    
    
    MAIN ENDP
   END MAIN
