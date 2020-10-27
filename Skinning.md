# Proj Car : 

Fonctionnement :
L'animation nous donne une nouvelle position local pour chaque bones.
Pour chaque bones, on le remet dans son repère local (m_bones_inverse_bind_matrices) pour lui appliquer sa matrice local d'animation et la world (local animation et world comprise dans le get world final -> bone.get_node()->get_world_matrix()). L'objet est donc bien animé a la bonne position dans le monde. On applique ensuite to_skeleton_space_matrix pour le ramener dans le repère du squelette.
Enfin dans le shader, on applique la world du squelette pour placer tous les vertex au bon endroit dans le world.

Update des matrices de bones pour le shader :
```c++

void skeleton_t::prepare_for_skinning()
{
	glm::mat4 to_skeleton_space_matrix = glm::identity<glm::mat4>();

	// Get bones matrices (root is first)
	for (size_t i = 0; i < m_bones.size(); i++)
	{
		bone_t& bone = m_bones[i];

		// Get parent root inverse to translate children to this space
		if (i == 0)
		{
			if(m_mesh_node)
				to_skeleton_space_matrix = glm::inverse(m_mesh_node->get_world_matrix());
		}

		m_bones_matrices[i] = to_skeleton_space_matrix * bone.get_node()->get_world_matrix() * m_bones_inverse_bind_matrices[i];
	}

	// Update buffer for shader
	OpenGL_driver_call(glNamedBufferData)(m_matrix_palette_id, m_bones_matrices.size() * sizeof(float) * 16, &m_bones_matrices.front(), GL_STREAM_DRAW);
}
```

Animation : 

```c++
void animation_t::update(float time_position)
{
     // update la set local avec de nouvelle valeur
     track.m_node->set_local_translation(t);
     track.m_node->set_local_scale(s);
     track.m_node->set_local_rotation(q);
}
```
Le shader :

```c++

#version 430 core

layout(location = 0) in vec3 in_position;
layout(location = 9) in vec4 in_bones_weights;
layout(location = 10) in vec4 in_bones_indices;

layout(std430, binding = 0) buffer skinning_skeleton_matrices
{
    mat4 skeleton_matrices[SKINNING_BONES_COUNT];
};

// Uniforms
uniform mat4 u_world_matrix;
uniform mat4 u_view_matrix;
uniform mat4 u_proj_matrix;

void main()
{
	vec4 vertex_i = vec4(in_position, 1.0);
	vec4 vertex_final  = vec4(0.0, 0.0, 0.0, 0.0);

	for(int i = 0; i < SKINNING_INFLUENCES_COUNT; ++i)
	{
		vec4 position_tmp = skeleton_matrices[int(in_bones_indices[i])] * vertex_i;
		vertex_final += position_tmp * in_bones_weights[i];
	}

	vertex_i = vec4(vertex_final.xyz, 1.0);

	mat4 world_view_proj = u_proj_matrix * u_view_matrix * u_world_matrix;
	gl_Position = world_view_proj * vertex_i;

}
```

# Ancien projet, HYPERION : 

```c++
void AnimationEntity::update(float iTime) {

	glm::mat4 t = Maths::createTransformationMatrix(_position, _rotX, _rotY, _rotZ, _scaleX, _scaleY, _scaleZ);
        _animator->update(iTime, t);
	writeBufferInShader(_rootJoint); // ecriture des current_transform des joints

}
```

```c++
bool Animator::update(float delta, const glm::mat4& iTransformation) {
	if (current_animation == nullptr) {
		return false;
	}

	increaseAnimationTime(delta);
	std::unordered_map<std::string, glm::mat4> currentPose = calculateCurrentAnimationPose();
	applyPoseToJoints(currentPose, entity->getRootJoint(), iTransformation);
	return true;
}

void Animator::applyPoseToJoints(std::unordered_map<std::string, glm::mat4> current_pose, Joint& joint, glm::mat4 parent_transform) 
{
	glm::mat4 current_local_transform = current_pose[joint._name];
	glm::mat4 current_transform = parent_transform * current_local_transform;
	for (Joint &child_joint : joint._child) {
		applyPoseToJoints(current_pose, child_joint, current_transform);
	}
	current_transform *= joint.getInverseBindTransform();
	joint.setAnimationTransform(current_transform);
}
```

le shader :

```c++
#version 400 core

layout(location = 0) in vec3 position;
layout(location = 3) in ivec3 JointIds;
layout(location = 4) in vec3 vertexWeight;

uniform mat4 projectionMatrix;
uniform mat4 viewMatrix;
uniform mat4 qjointTransforms[50];

void main()
{
	vec4 totalLocalPos = vec4(0.0);
	
	for(int i=0;i<3;i++){
		mat4 jointTransform = qjointTransforms[JointIds[i]];
		vec4 posePosition = jointTransform * vec4(position, 1.0);
		totalLocalPos += posePosition * vertexWeight[i];
	}

	gl_Position = projectionMatrix * viewMatrix * totalLocalPos;
}
```