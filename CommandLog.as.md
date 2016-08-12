```actionscript
package epicwar.haxe.battle.commands
{
   import epicwar.haxe.utils.IConfigPacker;
   import epicwar.haxe.battle.exceptions.UnknownCommandException;
   
   public class CommandLog implements IConfigPacker
   {
       
      public var list:Array;
      
      public var lastExtractedId:int;
      
      public var commandIdCounter:int;
      
      public function CommandLog()
      {
         lastExtractedId = -1;
         commandIdCounter = 0;
         list = [];
      }
      
      public function unpack(param1:String, param2:int = 0, param3:int = 0) : int
      {
         var _loc6_:* = null as String;
         var _loc7_:int = 0;
         var _loc8_:* = null as Command;
         var _loc9_:int = 0;
         var _loc10_:int = 0;
         var _loc11_:* = 0;
         var _loc12_:int = 0;
         var _loc13_:int = 0;
         var _loc4_:int = param1.indexOf("^",param2);
         _loc6_ = param1.substring(param2,_loc4_);
         var _loc5_:int = Std.parseInt(_loc6_);
         param2 = _loc4_ + 1;
         if(_loc5_ >= 1)
         {
            _loc4_ = param1.indexOf("`",param2);
            _loc6_ = param1.substring(param2,_loc4_);
            commandIdCounter = Std.parseInt(_loc6_);
            param2 = _loc4_ + 1;
            _loc4_ = param1.indexOf("`",param2);
            _loc6_ = param1.substring(param2,_loc4_);
            lastExtractedId = Std.parseInt(_loc6_);
            param2 = _loc4_ + 1;
            if(list == null)
            {
               list = [];
            }
            _loc4_ = param1.indexOf("!",param2);
            _loc6_ = param1.substring(param2,_loc4_);
            _loc7_ = Std.parseInt(_loc6_);
            param2 = _loc4_ + 1;
            _loc9_ = 0;
            while(_loc9_ < _loc7_)
            {
               _loc9_++;
               _loc10_ = _loc9_;
               _loc8_ = new Command();
               _loc11_ = int(param2);
               _loc12_ = param1.indexOf("^",_loc11_);
               _loc6_ = param1.substring(_loc11_,_loc12_);
               _loc13_ = Std.parseInt(_loc6_);
               _loc11_ = _loc12_ + 1;
               if(_loc13_ >= 1)
               {
                  _loc12_ = param1.indexOf("`",_loc11_);
                  _loc6_ = param1.substring(_loc11_,_loc12_);
                  _loc8_.col = Std.parseInt(_loc6_);
                  _loc11_ = _loc12_ + 1;
                  _loc12_ = param1.indexOf("`",_loc11_);
                  _loc6_ = param1.substring(_loc11_,_loc12_);
                  _loc8_.id = Std.parseInt(_loc6_);
                  _loc11_ = _loc12_ + 1;
                  _loc12_ = param1.indexOf("`",_loc11_);
                  _loc8_.kind = param1.substring(_loc11_,_loc12_);
                  _loc11_ = _loc12_ + 1;
                  _loc12_ = param1.indexOf("`",_loc11_);
                  _loc6_ = param1.substring(_loc11_,_loc12_);
                  _loc8_.row = Std.parseInt(_loc6_);
                  _loc11_ = _loc12_ + 1;
                  _loc12_ = param1.indexOf("`",_loc11_);
                  _loc6_ = param1.substring(_loc11_,_loc12_);
                  _loc8_.time = Std.parseInt(_loc6_);
                  _loc11_ = _loc12_ + 1;
                  _loc12_ = param1.indexOf("`",_loc11_);
                  _loc6_ = param1.substring(_loc11_,_loc12_);
                  _loc8_.typeId = Std.parseInt(_loc6_);
                  _loc11_ = _loc12_ + 1;
               }
               _loc6_ = "~" + (param3 + 1) + "~";
               _loc12_ = param1.indexOf(_loc6_,_loc11_);
               if(_loc12_ >= 0)
               {
                  _loc11_ = _loc12_ + _loc6_.length;
               }
               param2 = int(_loc11_);
               list.push(_loc8_);
            }
         }
         _loc6_ = "~" + param3 + "~";
         _loc4_ = param1.indexOf(_loc6_,param2);
         if(_loc4_ >= 0)
         {
            param2 = _loc4_ + _loc6_.length;
         }
         return param2;
      }
      
      public function push(param1:Command) : void
      {
         list.push(param1);
      }
      
      public function pack(param1:int = 0) : String
      {
         var _loc5_:* = null as Command;
         var _loc6_:* = null as String;
         var _loc2_:String = 1 + "^";
         _loc2_ = _loc2_ + (commandIdCounter + "`");
         _loc2_ = _loc2_ + (lastExtractedId + "`");
         _loc2_ = _loc2_ + (int(list.length) + "!");
         var _loc3_:int = 0;
         var _loc4_:Array = list;
         while(_loc3_ < int(_loc4_.length))
         {
            _loc5_ = _loc4_[_loc3_];
            _loc3_++;
            if(_loc5_ == null)
            {
               _loc2_ = _loc2_ + "`";
            }
            else
            {
               _loc6_ = 1 + "^";
               _loc6_ = _loc6_ + (_loc5_.col + "`");
               _loc6_ = _loc6_ + (_loc5_.id + "`");
               _loc6_ = _loc6_ + (_loc5_.kind + "`");
               _loc6_ = _loc6_ + (_loc5_.row + "`");
               _loc6_ = _loc6_ + (_loc5_.time + "`");
               _loc6_ = _loc6_ + (_loc5_.typeId + "`");
               _loc6_ = _loc6_ + ("~" + (param1 + 1) + "~");
               _loc2_ = _loc2_ + _loc6_;
            }
         }
         _loc2_ = _loc2_ + ("~" + param1 + "~");
         return _loc2_;
      }
      
      public function mergeList(param1:Array) : Array
      {
         var _loc5_:* = null as Command;
         var _loc6_:int = 0;
         var _loc7_:* = null as Array;
         var _loc8_:* = null as Command;
         var _loc2_:Array = list.copy();
         var _loc3_:Boolean = false;
         var _loc4_:int = 0;
         while(_loc4_ < int(param1.length))
         {
            _loc5_ = param1[_loc4_];
            _loc4_++;
            _loc3_ = false;
            _loc6_ = 0;
            _loc7_ = list;
            while(_loc6_ < int(_loc7_.length))
            {
               _loc8_ = _loc7_[_loc6_];
               _loc6_++;
               if(_loc8_.id == _loc5_.id)
               {
                  _loc3_ = true;
                  break;
               }
            }
            if(!_loc3_)
            {
               _loc2_.push(_loc5_);
            }
         }
         _loc2_.sort(function(param1:Command, param2:Command):int
         {
            return param1.id - param2.id;
         });
         return _loc2_;
      }
      
      public function merge(param1:CommandLog) : CommandLog
      {
         var _loc2_:CommandLog = new CommandLog();
         _loc2_.list = mergeList(param1.list);
         return _loc2_;
      }
      
      public function getCommands() : Array
      {
         return list.copy();
      }
      
      public function extractNextPart() : CommandLog
      {
         var _loc5_:* = null as Command;
         var _loc1_:Array = [];
         var _loc2_:* = lastExtractedId + 1;
         var _loc3_:int = 0;
         var _loc4_:Array = list;
         while(_loc3_ < int(_loc4_.length))
         {
            _loc5_ = _loc4_[_loc3_];
            _loc3_++;
            if(_loc5_.id >= _loc2_)
            {
               _loc1_.push(_loc5_);
               if(_loc5_.id > lastExtractedId)
               {
                  lastExtractedId = _loc5_.id;
               }
            }
         }
         if(int(_loc1_.length) == 0)
         {
            return null;
         }
         var _loc6_:CommandLog = new CommandLog();
         _loc6_.list = _loc1_;
         return _loc6_;
      }
      
      public function createCommand(param1:String) : Command
      {
         var _loc2_:Boolean = false;
         var _loc3_:String = param1;
         var _loc4_:String = _loc3_;
         if(_loc4_ != "cast")
         {
            if(_loc4_ != "spawn")
            {
               if(_loc4_ != "buySpell")
               {
                  if(_loc4_ != "finishBattle")
                  {
                     if(_loc4_ == "spawnClanFlag")
                     {
                     }
                     addr27:
                     if(!_loc2_)
                     {
                        throw new UnknownCommandException(param1,{
                           "fileName":"CommandLog.hx",
                           "lineNumber":46,
                           "className":"epicwar.haxe.battle.commands.CommandLog",
                           "methodName":"createCommand"
                        });
                     }
                     var _loc5_:Command = new Command();
                     _loc5_.kind = param1;
                     var _loc6_:int = commandIdCounter;
                     commandIdCounter = commandIdCounter + 1;
                     _loc5_.id = _loc6_;
                     list.push(_loc5_);
                     return _loc5_;
                  }
               }
            }
         }
         _loc2_ = true;
         §§goto(addr27);
      }
   }
}
```