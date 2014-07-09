Some functions hosted by the SWS/S&M extension can be called from ReaScripts (Python) and/or other extension plugins (C++).<br>
**To get the list of exported functions and detailed  documentation (parameters, return values, etc..): launch REAPER, Main menu > Help > HTML Lists > ReaScript documentation.**

On Windows OS, everything is automatically installed with the extension.<br>
**On OS X, make sure to use the double-click command when installing the extension. Also, scripts using SWS/S&M functions must reside in ~/Library/Application Support/REAPER/Scripts.**

Exported functions do not require the prefix `RPR_`, they have their own prefixes (this is to distinguish native and extension functions).
SNM_AddReceive() example: here the prefix is `SNM_` (which stands for "S&M") but there are other prefixes like `FNG_` ("fingers").

The way you can use such functions is the same on Windows OS and OSX. Your scripts just need to import "sws_python".
Note: when importing "sws_python", the modules "reaper_python" (functions exported by REAPER) and "re" (regex expressions) and are also indirectly imported. See examples below.<br>


**ReaScript Example:**

    from sws_python import *

    # adding a receive (min. 2 tracks must be selected for this example to work)
    SNM_AddReceive(RPR_GetSelectedTrack(0, 0), RPR_GetSelectedTrack(0, 1), -1)
    
    # getting a config var
    RPR_ShowConsoleMsg("Ticks: %d\n" % SNM_GetIntConfigVar("miditicksperbeat", -666))
    
    # getting/setting the source state of a take (an item must be selected for this example to work)
    fastStr = SNM_CreateFastString("")
    if SNM_GetSetSourceState(RPR_GetSelectedMediaItem(0, 0), -1, fastStr, False):
        RPR_ShowConsoleMsg(SNM_GetFastString(fastStr))
    # set source example: clear the active take of the 1st selected item
    SNM_SetFastString(fastStr, "<SOURCE EMPTY\n\n>\n")
    if SNM_GetSetSourceState(RPR_GetSelectedMediaItem(0, 0), -1, fastStr, True):
        RPR_UpdateTimeline()
        RPR_Undo_OnStateChangeEx2(0, "Clear take", -1, -1);

    SNM_DeleteFastString(fastStr) # you must delete strings created with SNM_CreateFastString()
