# PORTF-LIO-CONECTA
[README.md](https://github.com/user-attachments/files/35759261/README.md)

[config.exemplo.php](https://github.com/user-attachments/files/35759262/config.exemplo.php)
[index.php](https://github.com/user-attachments/files/35759264/index.php)
<img width="1200" height="630" alt="og-conecta" src="https://github.com/user-attachments/assets/708fe677-92c9-4208-8ebd-52c0a665f099" />
<img width="1208" height="184" alt="logo-conecta-wordmark-negativo" src="https://github.com/user-attachments/assets/e6b064c6-942f-4d17-a3e7-679199af047c" />
<img width="1208" height="184" alt="logo-conecta-wordmark-escuro" src="https://github.com/user-attachments/assets/43bcdfb9-5792-4f3c-a06d-0bea4eff439f" />
<img width="1208" height="184" alt="logo-conecta-wordmark" src="https://github.com/user-attachments/assets/2a658c8e-c7e1-476e-b209-024fe579d1a8" />
<img width="1212" height="262" alt="logo-conecta-negativo" src="https://github.com/user-attachments/assets/b500b9c3-f728-42a2-a9b0-48ec257a2b8a" />
<img width="1212" height="262" alt="logo-conecta-escuro" src="https://github.com/user-attachments/assets/4899e4ee-bc26-4e64-8448-a067bccaae14" />
<img width="1212" height="262" alt="logo-conecta" src="https://github.com/user-attachments/assets/a059de9c-7e50-4e51-9d7d-e7058c5db752" />
<img width="512" height="512" alt="icon-512" src="https://github.com/user-attachments/assets/6f695b4d-cd7a-4c81-b0d3-b930f05134b5" />
<img width="192" height="192" alt="icon-192" src="https://github.com/user-attachments/assets/73a249b0-a8c0-4bbd-b8e9-35b04ff4753f" />
<img width="64" height="64" alt="favicon-64" src="https://github.com/user-attachments/assets/e807da1b-ea39-4818-a326-35424298ebb3" />
<img width="32" height="32" alt="favicon-32" src="https://github.com/user-attachments/assets/c5da55eb-f18b-4bd5-8304-25306eb2fc1c" />
<img width="180" height="180" alt="apple-touch-icon" src="https://github.com/user-attachments/assets/66773b20-1bd4-4162-948f-396444ea5d8a" />
<img width="222" height="173" alt="simbolo-a" src="https://github.com/user-attachments/assets/b35252fc-dd5a-46b7-a050-f33349957fbb" />

[site.css](https://github.com/user-attachments/files/35759288/site.css)
[admin.css](https://github.com/user-attachments/files/35759289/admin.css)[site.js](https://github.com/user-attachments/files/35759294/site.js)
[admin.js](https://github.com/user-attachments/files/35759295/admin.js)[index.html](https://github.com/user-attachments/files/35759302/index.html)
[index.html](https://github.com/user-attachments/files/35759304/index.html)[index.html](https://github.com/user-attachments/files/35759314/index.html)
[index.html](https://github.com/user-attachments/files/35759311/index.html)
[index.html](https://github.com/user-attachments/files/35759307/index.html)

# Arquivos enviados pelo painel: apenas entrega estática, nada é executado aqui.
Options -Indexes -ExecCGI
<IfModule mod_php.c>
    php_flag engine off
</IfModule>
<IfModule mod_php7.c>
    php_flag engine off
</IfModule>
RemoveHandler .php .phtml .php3 .php4 .php5 .php7 .php8 .phar .pl .py .cgi .shtml
RemoveType .php .phtml .php3 .php4 .php5 .php7 .php8 .phar
<FilesMatch "(?i)\.(php\d?|phtml|phar|pl|py|cgi|sh|shtml|htaccess|htpasswd)$">
    <IfModule mod_authz_core.c>
        Require all denied
    </IfModule>
    <IfModule !mod_authz_core.c>
        Order allow,deny
        Deny from all
    </IfModule>
</FilesMatch><?php
declare(strict_types=1);

define('APP_VERSION', '1.0.0');
define('APP_DIR', __DIR__);
define('ROOT_DIR', dirname(__DIR__));
define('STORAGE_DIR', ROOT_DIR . '/storage');
define('UPLOADS_DIR', ROOT_DIR . '/uploads');

// Configuração opcional (copie config.exemplo.php para config.php)
if (is_file(ROOT_DIR . '/config.php')) {
    require ROOT_DIR . '/config.php';
}
defined('DEBUG') || define('DEBUG', false);
defined('DB_FILE') || define('DB_FILE', STORAGE_DIR . '/conecta.sqlite');

error_reporting(E_ALL);
ini_set('display_errors', DEBUG ? '1' : '0');
ini_set('log_errors', '1');
if (is_dir(STORAGE_DIR . '/logs') && is_writable(STORAGE_DIR . '/logs')) {
    ini_set('error_log', STORAGE_DIR . '/logs/php-error.log');
}
date_default_timezone_set('America/Sao_Paulo');
mb_internal_encoding('UTF-8');

require APP_DIR . '/lib/helpers.php';
require APP_DIR . '/lib/db.php';
require APP_DIR . '/lib/auth.php';
require APP_DIR . '/lib/media.php';
require APP_DIR . '/lib/content.php';

set_exception_handler(function (Throwable $e) {
    error_log('[conecta] ' . $e->getMessage() . ' em ' . $e->getFile() . ':' . $e->getLine());
    if (!headers_sent()) {
        http_response_code(500);
    }
    if (is_api_request()) {
        if (!headers_sent()) header('Content-Type: application/json; charset=utf-8');
        echo json_encode(['error' => DEBUG ? $e->getMessage() : 'Erro interno. Tente novamente.']);
        return;
    }
    echo '<!doctype html><meta charset="utf-8"><title>Erro</title><body style="font-family:system-ui;padding:40px;color:#100918">';
    echo '<h1 style="font-weight:800">Algo não saiu como esperado.</h1><p>Tente novamente em instantes.</p>';
    if (DEBUG) echo '<pre style="white-space:pre-wrap">' . e($e->getMessage() . "\n" . $e->getTraceAsString()) . '</pre>';
});

function app_run(): void
{
    $path = request_path();
    $method = $_SERVER['REQUEST_METHOD'] ?? 'GET';
    send_security_headers();
[admin.php](https://github.com/user-attachments/files/35759400/admin.php)[requests.php](https://github.com/user-attachments/files/35759407/requests.php)
[install.php](https://github.com/user-attachments/files/35759403/install.php)
[api.php](https://github.com/user-attachments/files/35759401/api.php)

    if (!app_installed()) {
        require APP_DIR . '/routes/install.php';[settings.php](https://github.com/user-attachments/files/35759408/settings.php)[request_view.php](https://github.com/user-attachments/files/35759427/request_view.php)
[projects.php](https://github.com/user-attachments/files/35759426/projects.php)
[project_edit.php](https://github.com/user-attachments/files/35759424/project_edit.php)
[portfolios.php](https://github.com/user-attachments/files/35759423/portfolios.php)
[portfolio_edit.php](https://github.com/user-attachments/files/35759422/portfolio_edit.php)
[notfound.php](https://github.com/user-attachments/files/35759421/notfound.php)
[media.php](https://github.com/user-attachments/files/35759420/media.php)
[login.php](https://github.com/user-attachments/files/35759419/login.php)
[layout.php](https://github.com/user-attachments/files/35759418/layout.php)
[install.php](https://github.com/user-attachments/files/35759416/install.php)
[dashboard.php](https://github.com/user-attachments/files/35759415/dashboard.php)
[customize.php](https://github.com/user-attachments/files/35759414/customize.php)
[crud_list.php](https://github.com/user-attachments/files/35759413/crud_list.php)
[crud_form.php](https://github.com/user-attachments/files/35759411/crud_form.php)
[audiovisual.php](https://github.com/user-attachments/files/35759409/audiovisual.php)

        install_dispatch($path, $method);
        return;
    }
    if ($path === '/instalar') {[audiovisual.php](https://github.com/user-attachments/files/35759355/audiovisual.php)[media.php](https://github.com/user-attachments/files/35759387/media.php)
[requests.php](https://github.com/user-attachments/files/35759373/requests.php)
[request_view.php](https://github.com/user-attachments/files/35759372/request_view.php)
[projects.php](https://github.com/user-attachments/files/35759371/projects.php)
[project[render.php](https://github.com/user-attachments/files/35759390/render.php)[public.php](https://github.com/user-attachments/files/35759398/public.php)
[helpers.php](https://github.com/user-attachments/files/35759397/helpers.php)
[db.php](https://github.com/user-attachments/files/35759396/db.php)
[content.php](https://github.com/user-attachments/files/35759395/content.php)
[auth.php](https://github.com/user-attachments/files/35759393/auth.php)
[admin_ui.php](https://github.com/user-attachments/files/35759391/admin_ui.php)
_edit.php](https://github.com/user-attachments/files/35759370/project_edit.php)
[portfolios.php](https://github.com/user-attachments/files/35759369/portfolios.php)
[portfolio_edit.php](https://github.com/user-attachments/files/35759367/portfolio_edit.php)
[notfound.php](https://github.com/user-attachments/files/35759365/notfound.php)
[media.php](https://github.com/user-attachments/files/35759364/media.php)
[login.php](https://github.com/user-attachments/files/35759362/login.php)
[layout.php](https://github.com/user-attachments/files/35759361/layout.php)
[install.php](https://github.com/user-attachments/files/35759360/install.php)
[dashboard.php](https://github.com/user-attachments/files/35759359/dashboard.php)
[customize.php](https://github.com/user-attachments/files/35759358/customize.php)
[crud_list.php](https://github.com/user-attachments/files/35759357/crud_list.php)
[crud_form.php](https://github.com/user-attachments/files/35759356/crud_form.php)

        redirect('/admin');
    }
    if ($path === '/admin' || str_starts_with($path, '/admin/')) {
        require APP_DIR . '/routes/admin.php';
        require APP_DIR . '/routes/api.php';
        admin_dispatch($path, $method);
        return;
    }
    require APP_DIR . '/routes/public.php';
    public_dispatch($path, $method);
}

<IfModule mod_authz_core.c>
    Require all denied
</IfModule>
<IfModule !mod_authz_core.c>
    Order allow,deny
    Deny from all
</IfModule>

<IfModule mod_headers.c>
    Header set X-Content-Type-Options "nosniff"
    Header set Content-Security-Policy "default-src 'none'; img-src 'self' data:; media-src 'self'; style-src 'unsafe-inline'; sandbox"
</IfModule>
[bootstrap.php](https://github.com/user-attachments/files/35759321/bootstrap.php)
[project.php](https://github.com/user-attachments/files/35759324/project.php)
[services.php](https://github.com/user-attachments/files/35759325/services.php)[settings.php](https://github.com/user-attachments/files/35759354/settings.php)
[portfolio.php](https://github.com/user-attachments/files/35759335/portfolio.php)
[personal.php](https://github.com/user-attachments/files/35759333/personal.php)
[layout.php](https://github.com/user-attachments/files/35759332/layout.php)
[home.php](https://github.com/user-attachments/files/35759331/home.php)
[contact.php](https://github.com/user-attachments/files/35759330/contact.php)
[category.php](https://github.com/user-attachments/files/35759329/category.php)
[about.php](https://github.com/user-attachments/files/35759328/about.php)
[404.php](https://github.com/user-attachments/files/35759327/404.php)
