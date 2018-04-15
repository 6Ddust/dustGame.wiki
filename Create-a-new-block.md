# How to create a new block

1. ## register an ID ##Fist at all,we should register an ID for your block.Add the English ID of your new block to header flie "dustGame_Const.h". 

2. ## create a texture ##New block needs a texture to display itself.Define a prefix "TEXTURE_" global character array constant as the new block texture in the "dustGame_Texture.h" file;

3. ## load this block   ##  In the "dustGame_Cmap.h" file, the function "displayMap()"should be add a block.You know how to do by looking the forword.

4. ## define block reaction event  ## Define it in function "blockReact".




人话：
/*做新方块的步骤：

1.在dustGame_Const.h文件里的枚举enum MAP_BLOCK中加入新方块的英文ID；

2.在dustGame_Texture.h文件里定义一个前缀TEXTURE_的全局字符数组常量作为新方块材质；

3.在dustGame_Cmap.h文件里将加载地图函数新增加载此方块的语句;

4.在blockReact()中定义方块触发动作；*/

