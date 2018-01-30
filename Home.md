Welcome to the IdentityServer4.MicroService wiki!

# 【微服务接口版本】与【Azure API Management】关系举例说明

1. 2018.1.1 发布了订单微服务到网关，路径为
	{gatewayServer}/order

2. 经过业务迭代，接口发现并修复若干Bug，部分接口新增了参数
	2017.2.1 发布了订单微服务的“修订版本 1”到网关，路径为
	{gatewayServer}/order;rev=1

	2017.4.15 继续修改，发布了订单微服务的“修订版本 2”到网关，路径为
	{gatewayServer}/order;rev=2

	2018.6.10 继续修改，发布了订单微服务的“修订版本 3”到网关，路径为
	{gatewayServer}/order;rev=3

3. 业务变更、开发人员等变更，接口需要重构
	2018.8.1 发布了订单微服务的 2.0版本，路径为
	{gatewayServer}/order/{operations}?api-version=v2