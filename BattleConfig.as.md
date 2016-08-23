```actionscript
package epicwar.haxe.battle.configs
{
   import epicwar.haxe.utils.IConfigPacker;
   import epicwar.haxe.battle.Battle;
   import haxe.ds.IntMap;
   import haxe.IMap;
   
   public class BattleConfig implements IConfigPacker
   {
      
      public static var SHOW_RESOURCES_WITH_BOOSTS:Boolean = false;
       
      public var type:String;
      
      public var topEvent:epicwar.haxe.battle.configs.TopEventConfig;
      
      public var rndSeed:int;
      
      public var resources:Array;
      
      public var regions:Array;
      
      public var pvpSettings:epicwar.haxe.battle.configs.PvpScoreConfig;
      
      public var maxPvpScore:int;
      
      public var map:epicwar.haxe.battle.configs.MapConfig;
      
      public var duration:int;
      
      public var defender:epicwar.haxe.battle.configs.DefenderConfig;
      
      public var battleVersion:String;
      
      public var attacker:epicwar.haxe.battle.configs.AttackerConfig;
      
      public function BattleConfig()
      {
         maxPvpScore = 5000;
         duration = 0;
         rndSeed = 0;
         type = "pvp";
         rndSeed = 1 + int(Std.random(9999));
         map = new epicwar.haxe.battle.configs.MapConfig();
         attacker = new epicwar.haxe.battle.configs.AttackerConfig();
         defender = new epicwar.haxe.battle.configs.DefenderConfig();
         resources = [];
         regions = [];
         battleVersion = Battle.getVersion();
      }
      
      public function unpack(param1:String, param2:int = 0, param3:int = 0) : int
      {
         var _loc6_:* = null as String;
         var _loc7_:* = null as epicwar.haxe.battle.configs.MapConfig;
         var _loc8_:* = 0;
         var _loc9_:* = 0;
         var _loc10_:int = 0;
         var _loc11_:* = 0;
         var _loc12_:int = 0;
         var _loc13_:* = null as CoordinateConfig;
         var _loc14_:int = 0;
         var _loc15_:int = 0;
         var _loc16_:* = 0;
         var _loc17_:int = 0;
         var _loc18_:int = 0;
         var _loc19_:* = null as RegionConfig;
         var _loc20_:* = null as ResourceConfig;
         var _loc21_:* = null as epicwar.haxe.battle.configs.PvpScoreConfig;
         var _loc22_:* = null as epicwar.haxe.battle.configs.TopEventConfig;
         var _loc4_:int = param1.indexOf("^",param2);
         _loc6_ = param1.substring(param2,_loc4_);
         var _loc5_:int = Std.parseInt(_loc6_);
         param2 = _loc4_ + 1;
         if(_loc5_ >= 1)
         {
            if(int(param1.charCodeAt(param2)) == 96)
            {
               attacker = null;
               param2++;
            }
            else
            {
               if(attacker == null)
               {
                  attacker = new epicwar.haxe.battle.configs.AttackerConfig();
               }
               param2 = int(attacker.unpack(param1,param2,param3 + 1));
            }
            if(int(param1.charCodeAt(param2)) == 96)
            {
               defender = null;
               param2++;
            }
            else
            {
               if(defender == null)
               {
                  defender = new epicwar.haxe.battle.configs.DefenderConfig();
               }
               param2 = int(defender.unpack(param1,param2,param3 + 1));
            }
            _loc4_ = param1.indexOf("`",param2);
            _loc6_ = param1.substring(param2,_loc4_);
            duration = Std.parseInt(_loc6_);
            param2 = _loc4_ + 1;
            if(int(param1.charCodeAt(param2)) == 96)
            {
               map = null;
               param2++;
            }
            else
            {
               if(map == null)
               {
                  map = new epicwar.haxe.battle.configs.MapConfig();
               }
               _loc7_ = map;
               _loc8_ = int(param2);
               _loc9_ = param3 + 1;
               _loc10_ = param1.indexOf("^",_loc8_);
               _loc6_ = param1.substring(_loc8_,_loc10_);
               _loc11_ = int(Std.parseInt(_loc6_));
               _loc8_ = _loc10_ + 1;
               if(_loc11_ >= 1)
               {
                  if(_loc7_.blockingCells == null)
                  {
                     _loc7_.blockingCells = [];
                  }
                  _loc10_ = param1.indexOf("!",_loc8_);
                  _loc6_ = param1.substring(_loc8_,_loc10_);
                  _loc12_ = Std.parseInt(_loc6_);
                  _loc8_ = _loc10_ + 1;
                  _loc14_ = 0;
                  while(_loc14_ < _loc12_)
                  {
                     _loc14_++;
                     _loc15_ = _loc14_;
                     _loc13_ = new CoordinateConfig();
                     _loc16_ = int(_loc8_);
                     _loc17_ = param1.indexOf("^",_loc16_);
                     _loc6_ = param1.substring(_loc16_,_loc17_);
                     _loc18_ = Std.parseInt(_loc6_);
                     _loc16_ = _loc17_ + 1;
                     if(_loc18_ >= 1)
                     {
                        _loc17_ = param1.indexOf("`",_loc16_);
                        _loc6_ = param1.substring(_loc16_,_loc17_);
                        _loc13_.col = Std.parseInt(_loc6_);
                        _loc16_ = _loc17_ + 1;
                        _loc17_ = param1.indexOf("`",_loc16_);
                        _loc6_ = param1.substring(_loc16_,_loc17_);
                        _loc13_.row = Std.parseInt(_loc6_);
                        _loc16_ = _loc17_ + 1;
                     }
                     _loc6_ = "~" + (_loc9_ + 1) + "~";
                     _loc17_ = param1.indexOf(_loc6_,_loc16_);
                     if(_loc17_ >= 0)
                     {
                        _loc16_ = _loc17_ + _loc6_.length;
                     }
                     _loc8_ = int(_loc16_);
                     _loc7_.blockingCells.push(_loc13_);
                  }
                  _loc10_ = param1.indexOf("`",_loc8_);
                  _loc6_ = param1.substring(_loc8_,_loc10_);
                  _loc7_.cols = Std.parseInt(_loc6_);
                  _loc8_ = _loc10_ + 1;
                  _loc10_ = param1.indexOf("`",_loc8_);
                  _loc6_ = param1.substring(_loc8_,_loc10_);
                  _loc7_.rows = Std.parseInt(_loc6_);
                  _loc8_ = _loc10_ + 1;
               }
               _loc6_ = "~" + _loc9_ + "~";
               _loc10_ = param1.indexOf(_loc6_,_loc8_);
               if(_loc10_ >= 0)
               {
                  _loc8_ = _loc10_ + _loc6_.length;
               }
               param2 = int(_loc8_);
            }
            if(regions == null)
            {
               regions = [];
            }
            _loc4_ = param1.indexOf("!",param2);
            _loc6_ = param1.substring(param2,_loc4_);
            _loc8_ = int(Std.parseInt(_loc6_));
            param2 = _loc4_ + 1;
            _loc9_ = 0;
            while(_loc9_ < _loc8_)
            {
               _loc9_++;
               _loc10_ = _loc9_;
               _loc19_ = new RegionConfig();
               _loc11_ = int(param2);
               _loc12_ = param1.indexOf("^",_loc11_);
               _loc6_ = param1.substring(_loc11_,_loc12_);
               _loc14_ = Std.parseInt(_loc6_);
               _loc11_ = _loc12_ + 1;
               if(_loc14_ >= 1)
               {
                  _loc12_ = param1.indexOf("`",_loc11_);
                  _loc6_ = param1.substring(_loc11_,_loc12_);
                  _loc19_.col = Std.parseInt(_loc6_);
                  _loc11_ = _loc12_ + 1;
                  _loc12_ = param1.indexOf("`",_loc11_);
                  _loc6_ = param1.substring(_loc11_,_loc12_);
                  _loc19_.height = Std.parseInt(_loc6_);
                  _loc11_ = _loc12_ + 1;
                  _loc12_ = param1.indexOf("`",_loc11_);
                  _loc6_ = param1.substring(_loc11_,_loc12_);
                  _loc19_.row = Std.parseInt(_loc6_);
                  _loc11_ = _loc12_ + 1;
                  _loc12_ = param1.indexOf("`",_loc11_);
                  _loc6_ = param1.substring(_loc11_,_loc12_);
                  _loc19_.width = Std.parseInt(_loc6_);
                  _loc11_ = _loc12_ + 1;
               }
               _loc6_ = "~" + (param3 + 1) + "~";
               _loc12_ = param1.indexOf(_loc6_,_loc11_);
               if(_loc12_ >= 0)
               {
                  _loc11_ = _loc12_ + _loc6_.length;
               }
               param2 = int(_loc11_);
               regions.push(_loc19_);
            }
            if(resources == null)
            {
               resources = [];
            }
            _loc4_ = param1.indexOf("!",param2);
            _loc6_ = param1.substring(param2,_loc4_);
            _loc8_ = int(Std.parseInt(_loc6_));
            param2 = _loc4_ + 1;
            _loc9_ = 0;
            while(_loc9_ < _loc8_)
            {
               _loc9_++;
               _loc10_ = _loc9_;
               _loc20_ = new ResourceConfig();
               _loc11_ = int(param2);
               _loc12_ = param1.indexOf("^",_loc11_);
               _loc6_ = param1.substring(_loc11_,_loc12_);
               _loc14_ = Std.parseInt(_loc6_);
               _loc11_ = _loc12_ + 1;
               if(_loc14_ >= 1)
               {
                  _loc12_ = param1.indexOf("`",_loc11_);
                  _loc6_ = param1.substring(_loc11_,_loc12_);
                  _loc20_.amount = Std.parseInt(_loc6_);
                  _loc11_ = _loc12_ + 1;
                  _loc12_ = param1.indexOf("`",_loc11_);
                  _loc6_ = param1.substring(_loc11_,_loc12_);
                  _loc20_.id = Std.parseInt(_loc6_);
                  _loc11_ = _loc12_ + 1;
                  if(_loc14_ >= 2)
                  {
                     _loc12_ = param1.indexOf("`",_loc11_);
                     if(param1.substring(_loc11_,_loc12_) == "1")
                     {
                        _loc20_.isTakenFromDefender = true;
                     }
                     else
                     {
                        _loc20_.isTakenFromDefender = false;
                     }
                     _loc11_ = _loc12_ + 1;
                     if(_loc14_ >= 3)
                     {
                        _loc12_ = param1.indexOf("`",_loc11_);
                        _loc6_ = param1.substring(_loc11_,_loc12_);
                        _loc20_.productionBuildingId = Std.parseInt(_loc6_);
                        _loc11_ = _loc12_ + 1;
                     }
                  }
               }
               _loc6_ = "~" + (param3 + 1) + "~";
               _loc12_ = param1.indexOf(_loc6_,_loc11_);
               if(_loc12_ >= 0)
               {
                  _loc11_ = _loc12_ + _loc6_.length;
               }
               param2 = int(_loc11_);
               resources.push(_loc20_);
            }
            _loc4_ = param1.indexOf("`",param2);
            _loc6_ = param1.substring(param2,_loc4_);
            rndSeed = Std.parseInt(_loc6_);
            param2 = _loc4_ + 1;
            if(_loc5_ >= 2)
            {
               _loc4_ = param1.indexOf("`",param2);
               _loc6_ = param1.substring(param2,_loc4_);
               maxPvpScore = Std.parseInt(_loc6_);
               param2 = _loc4_ + 1;
               if(int(param1.charCodeAt(param2)) == 96)
               {
                  pvpSettings = null;
                  param2++;
               }
               else
               {
                  if(pvpSettings == null)
                  {
                     pvpSettings = new epicwar.haxe.battle.configs.PvpScoreConfig();
                  }
                  _loc21_ = pvpSettings;
                  _loc8_ = int(param2);
                  _loc9_ = int(param1.indexOf("^",_loc8_));
                  _loc6_ = param1.substring(_loc8_,_loc9_);
                  _loc10_ = Std.parseInt(_loc6_);
                  _loc8_ = _loc9_ + 1;
                  if(_loc10_ >= 1)
                  {
                     _loc9_ = int(param1.indexOf("`",_loc8_));
                     _loc6_ = param1.substring(_loc8_,_loc9_);
                     _loc21_.eloCoefficient = Number(Std.parseFloat(_loc6_));
                     _loc8_ = _loc9_ + 1;
                     _loc9_ = int(param1.indexOf("`",_loc8_));
                     _loc6_ = param1.substring(_loc8_,_loc9_);
                     _loc21_.max = Std.parseInt(_loc6_);
                     _loc8_ = _loc9_ + 1;
                     _loc9_ = int(param1.indexOf("`",_loc8_));
                     _loc6_ = param1.substring(_loc8_,_loc9_);
                     _loc21_.maxPlayersDiff = Std.parseInt(_loc6_);
                     _loc8_ = _loc9_ + 1;
                  }
                  _loc6_ = "~" + (param3 + 1) + "~";
                  _loc9_ = int(param1.indexOf(_loc6_,_loc8_));
                  if(_loc9_ >= 0)
                  {
                     _loc8_ = _loc9_ + _loc6_.length;
                  }
                  param2 = int(_loc8_);
               }
               if(int(param1.charCodeAt(param2)) == 96)
               {
                  topEvent = null;
                  param2++;
               }
               else
               {
                  if(topEvent == null)
                  {
                     topEvent = new epicwar.haxe.battle.configs.TopEventConfig();
                  }
                  _loc22_ = topEvent;
                  _loc8_ = int(param2);
                  _loc9_ = int(param1.indexOf("^",_loc8_));
                  _loc6_ = param1.substring(_loc8_,_loc9_);
                  _loc10_ = Std.parseInt(_loc6_);
                  _loc8_ = _loc9_ + 1;
                  if(_loc10_ >= 1)
                  {
                     if(_loc22_.multipliers == null)
                     {
                        _loc22_.multipliers = [];
                     }
                     _loc9_ = int(param1.indexOf("!",_loc8_));
                     _loc6_ = param1.substring(_loc8_,_loc9_);
                     _loc11_ = int(Std.parseInt(_loc6_));
                     _loc8_ = _loc9_ + 1;
                     _loc14_ = 0;
                     while(_loc14_ < _loc11_)
                     {
                        _loc14_++;
                        _loc15_ = _loc14_;
                        _loc9_ = int(param1.indexOf("`",_loc8_));
                        _loc6_ = param1.substring(_loc8_,_loc9_);
                        _loc12_ = Std.parseInt(_loc6_);
                        _loc8_ = _loc9_ + 1;
                        _loc22_.multipliers.push(_loc12_);
                     }
                     _loc9_ = int(param1.indexOf("`",_loc8_));
                     _loc6_ = param1.substring(_loc8_,_loc9_);
                     _loc22_.resourceId = Std.parseInt(_loc6_);
                     _loc8_ = _loc9_ + 1;
                  }
                  _loc6_ = "~" + (param3 + 1) + "~";
                  _loc9_ = int(param1.indexOf(_loc6_,_loc8_));
                  if(_loc9_ >= 0)
                  {
                     _loc8_ = _loc9_ + _loc6_.length;
                  }
                  param2 = int(_loc8_);
               }
               _loc4_ = param1.indexOf("`",param2);
               type = param1.substring(param2,_loc4_);
               param2 = _loc4_ + 1;
               if(_loc5_ >= 3)
               {
                  _loc4_ = param1.indexOf("`",param2);
                  battleVersion = param1.substring(param2,_loc4_);
                  param2 = _loc4_ + 1;
               }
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
      
      public function pack(param1:int = 0) : String
      {
         var _loc3_:* = null as epicwar.haxe.battle.configs.MapConfig;
         var _loc4_:* = 0;
         var _loc5_:* = null as String;
         var _loc6_:int = 0;
         var _loc7_:* = null as Array;
         var _loc8_:* = null as CoordinateConfig;
         var _loc9_:* = null as String;
         var _loc10_:* = null as RegionConfig;
         var _loc11_:* = null as ResourceConfig;
         var _loc12_:* = null as epicwar.haxe.battle.configs.PvpScoreConfig;
         var _loc13_:* = null as epicwar.haxe.battle.configs.TopEventConfig;
         var _loc2_:String = 3 + "^";
         if(attacker == null)
         {
            _loc2_ = _loc2_ + "`";
         }
         else
         {
            _loc2_ = _loc2_ + attacker.pack(param1 + 1);
         }
         if(defender == null)
         {
            _loc2_ = _loc2_ + "`";
         }
         else
         {
            _loc2_ = _loc2_ + defender.pack(param1 + 1);
         }
         _loc2_ = _loc2_ + (duration + "`");
         if(map == null)
         {
            _loc2_ = _loc2_ + "`";
         }
         else
         {
            _loc3_ = map;
            _loc4_ = param1 + 1;
            _loc5_ = 1 + "^";
            _loc5_ = _loc5_ + (int(_loc3_.blockingCells.length) + "!");
            _loc6_ = 0;
            _loc7_ = _loc3_.blockingCells;
            while(_loc6_ < int(_loc7_.length))
            {
               _loc8_ = _loc7_[_loc6_];
               _loc6_++;
               if(_loc8_ == null)
               {
                  _loc5_ = _loc5_ + "`";
               }
               else
               {
                  _loc9_ = 1 + "^";
                  _loc9_ = _loc9_ + (_loc8_.col + "`");
                  _loc9_ = _loc9_ + (_loc8_.row + "`");
                  _loc9_ = _loc9_ + ("~" + (_loc4_ + 1) + "~");
                  _loc5_ = _loc5_ + _loc9_;
               }
            }
            _loc5_ = _loc5_ + (_loc3_.cols + "`");
            _loc5_ = _loc5_ + (_loc3_.rows + "`");
            _loc5_ = _loc5_ + ("~" + _loc4_ + "~");
            _loc2_ = _loc2_ + _loc5_;
         }
         _loc2_ = _loc2_ + (int(regions.length) + "!");
         _loc4_ = 0;
         _loc7_ = regions;
         while(_loc4_ < int(_loc7_.length))
         {
            _loc10_ = _loc7_[_loc4_];
            _loc4_++;
            if(_loc10_ == null)
            {
               _loc2_ = _loc2_ + "`";
            }
            else
            {
               _loc5_ = 1 + "^";
               _loc5_ = _loc5_ + (_loc10_.col + "`");
               _loc5_ = _loc5_ + (_loc10_.height + "`");
               _loc5_ = _loc5_ + (_loc10_.row + "`");
               _loc5_ = _loc5_ + (_loc10_.width + "`");
               _loc5_ = _loc5_ + ("~" + (param1 + 1) + "~");
               _loc2_ = _loc2_ + _loc5_;
            }
         }
         _loc2_ = _loc2_ + (int(resources.length) + "!");
         _loc4_ = 0;
         _loc7_ = resources;
         while(_loc4_ < int(_loc7_.length))
         {
            _loc11_ = _loc7_[_loc4_];
            _loc4_++;
            if(_loc11_ == null)
            {
               _loc2_ = _loc2_ + "`";
            }
            else
            {
               _loc5_ = 3 + "^";
               _loc5_ = _loc5_ + (_loc11_.amount + "`");
               _loc5_ = _loc5_ + (_loc11_.id + "`");
               _loc5_ = _loc5_ + ((_loc11_.isTakenFromDefender == true?"1":"0") + "`");
               _loc5_ = _loc5_ + (_loc11_.productionBuildingId + "`");
               _loc5_ = _loc5_ + ("~" + (param1 + 1) + "~");
               _loc2_ = _loc2_ + _loc5_;
            }
         }
         _loc2_ = _loc2_ + (rndSeed + "`");
         _loc2_ = _loc2_ + (maxPvpScore + "`");
         if(pvpSettings == null)
         {
            _loc2_ = _loc2_ + "`";
         }
         else
         {
            _loc12_ = pvpSettings;
            _loc5_ = 1 + "^";
            _loc5_ = _loc5_ + (_loc12_.eloCoefficient + "`");
            _loc5_ = _loc5_ + (_loc12_.max + "`");
            _loc5_ = _loc5_ + (_loc12_.maxPlayersDiff + "`");
            _loc5_ = _loc5_ + ("~" + (param1 + 1) + "~");
            _loc2_ = _loc2_ + _loc5_;
         }
         if(topEvent == null)
         {
            _loc2_ = _loc2_ + "`";
         }
         else
         {
            _loc13_ = topEvent;
            _loc5_ = 1 + "^";
            _loc5_ = _loc5_ + (int(_loc13_.multipliers.length) + "!");
            _loc4_ = 0;
            _loc7_ = _loc13_.multipliers;
            while(_loc4_ < int(_loc7_.length))
            {
               _loc6_ = _loc7_[_loc4_];
               _loc4_++;
               _loc5_ = _loc5_ + (_loc6_ + "`");
            }
            _loc5_ = _loc5_ + (_loc13_.resourceId + "`");
            _loc5_ = _loc5_ + ("~" + (param1 + 1) + "~");
            _loc2_ = _loc2_ + _loc5_;
         }
         _loc2_ = _loc2_ + (type + "`");
         _loc2_ = _loc2_ + (battleVersion + "`");
         _loc2_ = _loc2_ + ("~" + param1 + "~");
         return _loc2_;
      }
      
      public function getTopEvent() : epicwar.haxe.battle.configs.TopEventConfig
      {
         return topEvent;
      }
      
      public function getResourcesForDistribution() : Array
      {
         return resources;
      }
      
      public function getRegions() : Array
      {
         return regions;
      }
      
      public function getPvpSettings() : epicwar.haxe.battle.configs.PvpScoreConfig
      {
         return pvpSettings;
      }
      
      public function getAllStarmoney() : int
      {
         var _loc4_:* = null as BuildingConfig;
         var _loc1_:* = 0;
         var _loc2_:int = 0;
         var _loc3_:Array = defender.getBuildings();
         while(_loc2_ < int(_loc3_.length))
         {
            _loc4_ = _loc3_[_loc2_];
            _loc2_++;
            _loc1_ = _loc1_ + _loc4_.lootedStarmoney;
         }
         return _loc1_;
      }
      
      public function getAllResources() : Array
      {
         return _getAllResources(false);
      }
      
      public function autoFight(param1:String) : Battle
      {
         var _loc2_:Battle = new Battle();
         _loc2_.configure(this);
         _loc2_.autoFight(param1);
         return _loc2_;
      }
      
      public function addTopEvent() : epicwar.haxe.battle.configs.TopEventConfig
      {
         if(topEvent == null)
         {
            topEvent = new epicwar.haxe.battle.configs.TopEventConfig();
         }
         return topEvent;
      }
      
      public function addResource(param1:int, param2:int, param3:Boolean) : ResourceConfig
      {
         var _loc4_:ResourceConfig = new ResourceConfig();
         _loc4_.id = param1;
         _loc4_.amount = param2;
         _loc4_.isTakenFromDefender = param3;
         resources.push(_loc4_);
         return _loc4_;
      }
      
      public function addRegion(param1:int, param2:int, param3:int, param4:int) : RegionConfig
      {
         var _loc5_:RegionConfig = new RegionConfig();
         _loc5_.col = param1;
         _loc5_.row = param2;
         _loc5_.width = param3;
         _loc5_.height = param4;
         regions.push(_loc5_);
         return _loc5_;
      }
      
      public function addPvpScoreSettings() : epicwar.haxe.battle.configs.PvpScoreConfig
      {
         if(pvpSettings == null)
         {
            pvpSettings = new epicwar.haxe.battle.configs.PvpScoreConfig();
         }
         return pvpSettings;
      }
      
      public function _getAllResources(param1:Boolean) : Array
      {
         var _loc3_:* = null as Array;
         var _loc6_:* = null as BuildingConfig;
         var _loc8_:* = null as ResourceConfig;
         var _loc9_:* = NaN;
         var _loc10_:Number = NaN;
         var _loc11_:* = null as ResourceConfig;
         var _loc12_:* = null as ResourceConfig;
         var _loc13_:* = null as ResourceConfig;
         var _loc14_:Boolean = false;
         var _loc15_:* = false;
         var _loc16_:* = NaN;
         var _loc17_:* = null as String;
         var _loc18_:int = 0;
         var _loc19_:* = null as BoostConfig;
         var _loc20_:* = null as String;
         var _loc21_:* = null as String;
         var _loc22_:* = null as String;
         var _loc23_:* = null as String;
         var _loc24_:* = null as String;
         var _loc2_:Array = resources.copy();
         var _loc4_:int = 0;
         var _loc5_:Array = defender.getBuildings();
         while(_loc4_ < int(_loc5_.length))
         {
            _loc6_ = _loc5_[_loc4_];
            _loc4_++;
            _loc3_ = _loc6_.getResources();
            if(int(_loc3_.length) > 0)
            {
               _loc2_ = _loc2_.concat(_loc3_);
            }
         }
         var _loc7_:IMap = new IntMap();
         _loc5_ = attacker.getBoosts();
         _loc4_ = 0;
         while(_loc4_ < int(_loc2_.length))
         {
            _loc12_ = _loc2_[_loc4_];
            _loc4_++;
            _loc13_ = new ResourceConfig();
            _loc13_.id = _loc12_.id;
            _loc13_.amount = _loc12_.amount;
            _loc13_.isTakenFromDefender = _loc12_.isTakenFromDefender;
            _loc13_.productionBuildingId = _loc12_.productionBuildingId;
            _loc8_ = _loc13_;
            if(param1)
            {
               _loc14_ = _loc8_.isTakenFromDefender;
               _loc15_ = _loc8_.productionBuildingId != 0;
               _loc16_ = 1;
               _loc17_ = "bonusBattleResource_" + _loc8_.id;
               _loc18_ = 0;
               while(_loc18_ < int(_loc5_.length))
               {
                  _loc19_ = _loc5_[_loc18_];
                  _loc18_++;
                  _loc20_ = _loc19_.kind;
                  _loc21_ = _loc20_;
                  _loc22_ = _loc20_;
                  if(_loc22_ == "bonusBattleResources")
                  {
                     if(_loc14_ || Boolean(_loc15_))
                     {
                        _loc23_ = _loc19_.type;
                        _loc24_ = _loc23_;
                        if(_loc24_ == "*")
                        {
                           _loc16_ = Number(_loc16_ + (_loc19_.value - 1));
                        }
                        else if(_loc24_ != "+")
                        {
                        }
                     }
                  }
                  else if(_loc21_ == _loc17_)
                  {
                     _loc22_ = _loc19_.type;
                     _loc23_ = _loc22_;
                     if(_loc23_ == "*")
                     {
                        _loc16_ = Number(_loc16_ + (_loc19_.value - 1));
                     }
                     else if(_loc23_ != "+")
                     {
                     }
                  }
               }
               _loc9_ = Number(_loc16_);
            }
            else
            {
               _loc9_ = 1;
            }
            _loc10_ = _loc8_.amount * _loc9_;
            _loc8_.amount = int(_loc10_);
            _loc11_ = _loc7_.h[_loc8_.id];
            if(_loc11_ == null)
            {
               _loc11_ = _loc8_;
               _loc7_.h[_loc8_.id] = _loc11_;
            }
            else
            {
               _loc11_.amount = _loc11_.amount + _loc8_.amount;
            }
         }
         var _loc25_:Array = [];
         var _loc26_:* = _loc7_.iterator();
         while(_loc26_.hasNext())
         {
            _loc12_ = _loc26_.next();
            _loc25_.push(_loc12_);
         }
         return _loc25_;
      }
   }
}
```