在test中，由于参数open-in-view不起作用，在使用是会报
org.hibernate.LazyInitializationException: could not initialize proxy - no Session 错误，
在实际上的开发中需要的在参数中加入：
# 关闭默认的interceptor方式，自行使用filter方式。因为要使用shiro，shiro是filter，open session in view要在shiro之前打开
****spring.jpa.open-in-view=True****
