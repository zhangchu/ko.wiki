# 定义
在统一入口头部，预先定义好数据库的连接参数：

    define('KO_DB_HOST', '...');
    define('KO_DB_USER', '...');
    define('KO_DB_PASS', '...');
    define('KO_DB_NAME', '...');

# 常用接口
插入数据

    public function iInsert($aData, $aUpdate = array(), $aChange = array(), $oOption = null);
    public function aInsert($aData, $aUpdate = array(), $aChange = array(), $oOption = null);
    public function aInsertMulti($aData, $oOption = null);

更新数据

    public function iUpdate($vKey, $aUpdate, $aChange = array(), $oOption = null);
    public function iUpdateByCond($oOption, $aUpdate, $aChange = array());

删除数据

    public function iDelete($vKey, $oOption = null);
    public function iDeleteByCond($oOption);

查询数据

    public function aGet($vKey);
    public function aGetListByKeys($aKey, $sKeyField = '');
    public function aGetList($oOption);
