实现net.jplugin.ext.webasic.api.WebFilter类的子类，然后在Plugin类的构造函数中添加如下注册代码：
    
    ExtensionWebHelper.addWebFilterExtension(this,  子类);

比如，为了确保经过授权才能登陆，可以写如下filter类：

    public class MyWebFilter implements WebFilter {
	/**
	 * 判断session中没有userid，则跳转到登录页
	 */
	public boolean doFilter(HttpServletRequest req, HttpServletResponse res) {
		String userid = (String)req.getSession().getAttribute("userid");
		if ("".equals(userid) || userid==null){
			try {
				res.sendRedirect("/myapp/login.html");
			} catch (IOException e) {
				e.printStackTrace();
			}
			return false;
		}else{
			return true;
		}
	}

        public void doAfter(HttpServletRequest req, HttpServletResponse res, Throwable th){
        }
    }
然后在Plugin主类的构造函数中加入：

    ExtensionWebHelper.addWebFilterExtension(this,  MyWebFilter.class);
