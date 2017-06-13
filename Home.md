**PROJECT STATUS REPORT**

**AUTOMATION OF MICROFLUIDIC CANCER CELL PACKING**

**WORK COMPLETED LAST WEEK**

Last week we decided that flow control should be carried out using flow sensor instead of image processing. We could use Electromagnetic flow sensor or Thermal mass flow sensor if suitable. A Microfluidic flow sensor compatible with Elveflow MUX and OB1 is Elveflow Flow sensor that works with OB1 in PID feedback loop to control the flow and prevent clogging. 

Additionally, by coordination with Vishnu I got Elveflow MUX to our lab on Friday and started working on the Python code libraries of Elve flow MUX. 
As an initial step, I am trying to switch the valves by providing input via Python code. Currently using int32_t __cdecl MUX_Dist_Get_Valve(int32_t MUX_Dist_ID_in, int32_t *selected_Valve) I could get the active valve. I have developed the code to open and close the valve with respect to the input I provide but this is still not working properly. 

**WORK PLANNED FOR NEXT WEEK**

For next week, I will try to resolve the issues with code and understand how int32_t __cdecl MUX_Set_indiv_valve(int32_t MUX_ID_in, int32_t Input, int32_t Ouput, int32_t OpenClose) works. 
Target for next week is to make Elveflow MUX respond to the logic provided by example code.


