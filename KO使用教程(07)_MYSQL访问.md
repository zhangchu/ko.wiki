# 定义
在统一入口头部，预先定义好数据库的连接参数：

    define('KO_DB_HOST', '...');
    define('KO_DB_USER', '...');
    define('KO_DB_PASS', '...');
    define('KO_DB_NAME', '...');

# 常用接口
参考类Ko_Dao_Config
## 插入数据

    // 返回自增长id
    public function iInsert($aData, $aUpdate = array(), $aChange = array(), $oOption = null);
    // 除了自增长id，还能返回affectedrows
    public function aInsert($aData, $aUpdate = array(), $aChange = array(), $oOption = null);
    // 批量插入
    public function aInsertMulti($aData, $oOption = null);

## 更新数据

    // 根据唯一键更新数据（单条更新）
    public function iUpdate($vKey, $aUpdate, $aChange = array(), $oOption = null);
    // 根据条件更新数据（批量更新）
    public function iUpdateByCond($oOption, $aUpdate, $aChange = array());

## 删除数据

    // 根据唯一键删除数据（单条删除）
    public function iDelete($vKey, $oOption = null);
    // 根据条件删除数据（批量删除）
    public function iDeleteByCond($oOption);

## 查询数据

    // 根据一个唯一键查询数据
    public function aGet($vKey);
    // 根据多个唯一键查询数据
    public function aGetListByKeys($aKey, $sKeyField = '');
    // 根据条件查询数据
    public function aGetList($oOption);
