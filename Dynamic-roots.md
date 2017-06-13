Inspired by issue #2. Setting root path dynamically in widget.

1. Create custom action instead `ConnectorAction`:
```php
public function actionConnector()
{
    $path = \Yii::$app->request->getQueryParam('path');
    $path = trim($path, '/');
    // todo: clean and validate path
    if (empty($path)) {
        $path = 'uploads';
    }
    $options = [
        'roots' => [
            [
                'driver' => 'LocalFileSystem',
                'path' => Yii::getAlias('@webroot') . DIRECTORY_SEPARATOR . $path,
                'URL' => Yii::getAlias('@web') . '/' . $path . '/',
                'mimeDetect' => 'internal',
                'imgLib' => 'gd',
                'accessControl' => function ($attr, $path) {
                    return (strpos(basename($path), '.') === 0) ? !($attr == 'read' || $attr == 'write') : null;
                },
            ],
        ],
    ];
    \Yii::$app->response->format = \yii\web\Response::FORMAT_RAW;
    (new \elFinderConnector(new \elFinder($options)))->run();
}
```

2. Extend CKEditorAction:
```php
class CustomCKEditorAction extends \alexantr\elfinder\CKEditorAction
{
    public function run()
    {
        $path = \Yii::$app->request->getQueryParam('path');
        $this->connectorRoute = [$this->connectorRoute, 'path' => $path];
        return parent::run();
    }
}
```

3. Set news class in CKEditor config:
```php
    'ckeditor' => [
        'class' => CustomCKEditorAction::className(),
        'connectorRoute' => 'connector',
    ],
```

4. Set path in CKEditor widget:
```php
'filebrowserBrowseUrl' => yii\helpers\Url::to(['elfinder/ckeditor', 'path' => 'uploads/pictures/cats']),
```