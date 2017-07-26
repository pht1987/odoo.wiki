# Kiến trúc
![](https://bam.files.bbci.co.uk/bam/live/content/zjg2n39/large)

 Client <-> Server <-> Database

![](http://static.commentcamarche.net/ccm.net/pictures/9GatoZx2-jsp1-s-.png)

# Server

## 1. Tạo server

Sử dụng thư viện [pyramid](https://trypyramid.com/) và [wsgiref](http://eddmann.com/posts/understanding-python-wsgi-with-examples/) để tạo server. 

Đặt tên file là server.py, import các gói thư viện:
    
    from wsgiref.simple_server import make_server
    from pyramid.config import Configurator
    from pyramid.response import Response


Code để run server

    def hello_world(request):
        parameters = request.params.getall("your_name")  
        #connect_db(parameters[0])      
        return Response('Hello World!')
    
    if __name__ == '__main__':
        with Configurator() as config:
            config.add_route('hello', '/hello')
            config.add_view(hello_world, route_name='hello')
            app = config.make_wsgi_app()
        server = make_server('0.0.0.0', 6543, app)
        server.serve_forever()

Run server bằng lệnh ```python server.py``` hoặc chạy trong Pycharm. Truy cập địa chỉ http://localhost:6543/hello

## 2. Kết nối tới Database

    import psycopg2


    def connect_db(your_name):
        conn = psycopg2.connect("dbname='odoo' user='odoo' host='127.0.0.1' password='odoo'")
        cur = conn.cursor()
        sql = "insert into test_db (user_name) values('" + your_name + "')"
        cur.execute(sql)
        cur.execute("""SELECT user_name from test_db""")
        rows = cur.fetchall()
        for row in rows:
            print "   ", row[0]

        conn.commit()
        conn.close()

## 3. Tạo bảng dữ liệu trong Database

Sử dụng pgAdmin để tạo bảng ```test_db```

![](http://i.imgur.com/76Sfqga.png)

# Client 